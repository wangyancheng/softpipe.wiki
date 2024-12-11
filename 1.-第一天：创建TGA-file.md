`今天的工作是，创建TGA file用于存储渲染后的结果。`
# TGA文件格式
Truevision TGA,通常称为TARGA,是由Truevision科技公司开发的光栅图像格式。

### Header
* Image ID length：图像ID字段包含的字节数
* Color map type：是否包含color map
* Image type：图像类型
> * 0 没有图像数据
> * 1 张未压缩的彩色映射图像
> * 2 未压缩的真彩色图像
> * 3 未压缩的灰度图像
> * 9 游程编码彩色映射图像
> * 10 游程编码真彩色图像
> * 11 游程编码灰度图像
* First entry index：文件包含的第一个color map的索引
* Color map length：文件中包含的color map数量
* Color map entry size：每个color map的位数
* X-origin：原点位于显示器左下角的绝对位置
* Y-origin：与X原点相同
* Image width：以像素为单位的宽度
* Image height：以像素为单位的高度
* Pixel depth：每像素位数
* Image descriptor：位3-0给出alpha通道深度，位5-4给出像素顺序。
图像描述符字节的位 4 表示像素排序方式为从右到左（如果设置）。位 5 表示像素排序方式为从上到下。否则，像素将按从下到上、从左到右的顺序存储。

参考:https://en.wikipedia.org/wiki/Truevision_TGA
# 游程编码
运行长度编码（run-length encoding RLE），就称行程长度码或变动长度编码，是一种与资料性质无关的无损数据压缩技术，基于“使用变动长度的码来取代连续重复出现的原始资料"来实现压缩。
举例来说，一组资料串"AAAABBBCCDEEEE"，由4个A、3个B、2个C、1个D、4个E组成，经过变动长度编码法可将资料压缩为4A3B2C1D4E（由14个单位转成10个单位）。
### 压缩
先使用一个暂存函数Q读取第一个资料，接着将下一个资料与Q值比，若资料相同，则计数器加1；若资料不同，则将计数器存的数值以及Q值输出，再初始计数器为，Q值改为下一个资料。以此类推，完成资料压缩。

    input：AAABCCBCCCCAA
    for i=1:size (input)
        if(Q = input(i))
            計數器+1
        else
            output的前項=計數器的值, output的下一項=Q值,
            Q換成input(i)，計數器值換成0
        end
    end
### 解压缩
其方法为逐一读取整数（以C表示）与资料（以B表示），将C与B的二进制码分别转成十进制整数以及原始资料符号，最后输出共C次资料B，即完成一次资料解压缩；接着重复上述步骤，完成所有资料输出。

_参考：https://zh.wikipedia.org/wiki/%E6%B8%B8%E7%A8%8B%E7%BC%96%E7%A0%81_
# 主要数据结构
### TGAColor
     typedef struct{
	union {
		struct {
			unsigned char b, g, r, a;
		};
		unsigned char raw[4]; 
		unsigned int val;
	};
	int bytespp;
    }TGAColor;
改结构定义一个颜色。
### TGA_Header
    #pragma pack(push,1)
    typedef struct{
	char idlength;           //Length of the image ID field
	char colormaptype;		//Whether a color map is included
	char datatypecode;		//Image type. 10: run-length encoded true-color image
	short colormaporigin;   //index of first color map entry that is included in the file 
	short colormaplength;	//number of entries of the color map that are included in the file
	char colormapdepth;		//number of bits per color map entry
	short x_origin;			//absolute coordinate of lower-left corner for displays where origin is at the lower left
	short y_origin;			//as for X-origin
	short width;			//width in pixels
	short height;			//height in pixels
	char  bitsperpixel;		//bits per pixel
	char  imagedescriptor;	//bits 3–0 give the alpha channel depth, bits 5–4 give pixel ordering
							/*Bit 4 of the image descriptor byte indicates right-to-left pixel ordering if set. 
							Bit 5 indicates an ordering of top-to-bottom. Otherwise, pixels are stored in bottom-to-top, left-to
    }TGA_Header;
该数据结构定义TGA文件的头。
### TGAImage
    typedef struct{
	unsigned char* data;
	int width;
	int height;
	int bytespp;
    }TGAImage;
该结构定义TGA图像在内存中的形式。
# 主要方法
### tgai_create
创建TGA内存映像

    TGAImage tgai_create(int w, int h, int bpp);
### tgai_release
释放TGA内存映像

    void tgai_release(TGAImage img);
### tgai_get
从TGA内存映像中获得某点的颜色

    TGAColor tgai_get(TGAImage img, int x, int y);
### tgai_set
设置TGA内存影响某点的颜色

    bool tgai_set(TGAImage img, int x, int y, TGAColor c);
### tgai_flip_vertically
TGA内存映像水平翻转

    bool tgai_flip_vertically(TGAImage img);
### tgai_flip_horizontally
TGA内存映像垂直翻转

    bool tgai_flip_horizontally(TGAImage img);
### tgai_read_file
读TGA文件到内存中

    bool tgai_read_file(TGAImage img, const char *filename);
### tgai_write_tga_file
把TGA内存映像写入文件中

    bool tgai_write_tga_file(TGAImage img, const char *filename, bool rle);

_代码：https://github.com/wangyancheng/softpipe/tree/cfba3053e7da29c0b9623f75f8bd68e9b501f9a6_