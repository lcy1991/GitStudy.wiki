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