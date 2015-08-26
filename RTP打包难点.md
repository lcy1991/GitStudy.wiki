# RTP打包难点：如何确定每个NALU时间戳 #
属于相同帧的NALU具有相同的时间戳，每一帧时间戳递增，时间戳起始为一个随机数，后续累加，如何确定H264帧之间的分界NALU呢？
## H264码流结构 ##
![](http://i.imgur.com/3FPYRd3.png)
NALU头包含了NALU的类型，但是类型无法判断NALU是否属于同一帧，只有依靠Slice来判断。Slice的语法参考H.264规范。

    Nal_unit_type    NAL类型              C
    0                未使用 
    1          不分区、非 IDR 图像的片      2，3，4
    2          片分区 A                   2
    3          片分区 B                   3
    4          片分区 C                   4
    5          IDR 图像中的片              2，3
    6          补充增强信息单元(SEI)       5
	7          序列参数集                   0
    8          图像参数集                  1
    9          分界符                      6
    10         序列结束                    7
    11         码流结束                    8
    12         填充                        9
    13~23      保留 
    24~31      未使用  

对于类型是7、8的NAL Slice Header是没有**first_mb_in_slice**这个参数的，通过first_mb_in_slice可以判断一帧的开始。
## 计算Slice的first_mb_in_slice ##
slice header的部分元素  
*ue(v)：无符号整数指数哥伦布码编码的语法元素，左位在先。*

    slice_header( ) {         C          描述符
    first_mb_in_slice         2          ue(v) 
    slice_type                2          ue(v) 
    pic_parameter_set_id      2          ue(v) 
    frame_num                 2          u(v) 

想要得到first_mb_in_slice必须进行指数哥伦布解码。解析过程是由比特流当前位置比特开始读取，包括非0比特，直至leading_bits 的数量为0（就是找到第一个非零比特）。具体过程如下所示：

    leadingZeroBits = −1; 
    for( b = 0; !b; leadingZeroBits++ ) 
    b = read_bits(1) 
变量codeNum 按照如下方式赋值：
    
    codeNum = 2^leadingZeroBits - 1 + read_bits( leadingZeroBits )
这里read_bits( leadingZeroBits )的返回值使用高位在先的二进制无符号整数表示。
下表给出了指数哥伦布编码的结构，将比特串分为“前缀”和“后缀”两个部分。“前缀”通过上面计算
leadingZeroBits的伪码解析，在表中的比特串栏中以0或者1表示；“后缀”通过codeNum的计算解析，在表中以xi表示，I的范围时从0到leadingZeroBits − 1，每个xi可以取0或者1。
![](http://i.imgur.com/694Z7RB.png)

下图说明了codeNum 值对应的比特串分配。

![](http://i.imgur.com/8CgKnbi.png)

如果语法元素编码为ue(v)，语法元素值等于codeNum。
解码方法参考：
[http://blog.csdn.net/carrotchen/article/details/5664623](http://blog.csdn.net/carrotchen/article/details/5664623 "解码方法")