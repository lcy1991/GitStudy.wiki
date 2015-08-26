# RTP打包难点：如何确定每个NALU时间戳 #
属于相同帧的NALU具有相同的时间戳，每一帧时间戳递增，时间戳起始为一个随机数，后续累加，如何确定H264帧之间的分界NALU呢？
## H264码流结构 ##
![](http://i.imgur.com/3FPYRd3.png)
NALU头包含了NALU的类型，但是类型无法判断NALU是否属于同一帧，只有依靠Slice来判断。Slice的语法参考H.264规范。
