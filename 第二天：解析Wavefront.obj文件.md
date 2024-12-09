_今天的工作是：解析Wavefront.obj文件，并完成简单的矢量和动态数组。_
# 矢量计算
### 向量点乘（内积）
![点乘公式](https://github.com/user-attachments/assets/d1d32ce5-78f6-4616-869d-f4461ee73b12) 

点乘的几何意义是可以用来表征或计算两个向量之间的夹角，以及在b向量在a向量方向上的投影。使用点乘可以很容易测试两个向量是否正交或平行。

![image](https://github.com/user-attachments/assets/4bfffeff-0cc2-4b32-9939-41b05d2ea9e3)

![image](https://github.com/user-attachments/assets/54e0dc8b-f934-4976-9972-ed749bbc5dcf)
### 向量叉乘（外积）
![image](https://github.com/user-attachments/assets/7520ea75-31c2-4a19-a883-b80154473d55)
![image](https://github.com/user-attachments/assets/c0e3bd83-191b-487e-a1e7-8b25c4ffdfab)

在三维几何中，向量a和向量b的叉乘结果是一个向量，更为熟知的叫法是法向量，该向量垂直于a和b向量构成的平面。

在3D图像学中，叉乘的概念非常有用，可以通过两个向量的叉乘，生成第三个垂直于a，b的法向量，从而构建X、Y、Z坐标系。如下图所示：叉乘图
![image](https://github.com/user-attachments/assets/f915ec7c-8e11-4721-ae86-4e210a1b785d)


在二维空间中，叉乘还有另外一个几何意义就是：aXb等于由向量a和向量b构成的平行四边形的面积。
参考:https://wetts.github.io/2019/08/14/%E6%95%B0%E5%AD%A6/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0/%E5%90%91%E9%87%8F%E7%82%B9%E4%B9%98%EF%BC%88%E5%86%85%E7%A7%AF%EF%BC%89%E5%92%8C%E5%8F%89%E4%B9%98%EF%BC%88%E5%A4%96%E7%A7%AF%E3%80%81%E5%90%91%E9%87%8F%E7%A7%AF%EF%BC%89%E6%A6%82%E5%BF%B5%E5%8F%8A%E5%87%A0%E4%BD%95%E6%84%8F%E4%B9%89%E8%A7%A3%E8%AF%BB/
# 动态数组
直接采用：https://github.com/Mashpoe/c-vector

创建动态数组：

    char* char_vec = vector_create();
    int* int_vec = vector_create();
    struct foo* foo_vec = vector_create();
添加和访问vector元素

    char* char_vec = vector_create();
    // add an item
    vector_add(&char_vec, 'a');
    // print the item from the vector
    printf("first item: %c\n", char_vec[0]);
如果使用vector定义，需要强制类型转换为实际类型

    // recommended vector use
    int* foo = vector_create();
    
    vector_add(&foo, 5);

    // reassignment
    foo[0] = 3;
    
    
    // generic vector (not recommended)
    vector bar = vector_create();

    vector_add(&(int*)bar, 3);
    
    ((int*)bar)[0] = 5; // we have to cast to an int* so we can properly access vector elements
# Wavefront.obj文件
OBJ是Wavefront科技开发的一种几何体图形文件格式。
OBJ文件格式是表示三维几何图形的简单数据格式，包含每个顶点的位置、UV映射、法线，以及组成面（多边形）的顶点列表等。因为该格式中的顶点默认均以逆时针方向存储，所以无需保存面法线数据。虽然OBJ文件格式中的坐标没有具体的单位，但是文件中可以注释的形式标注缩放信息。

例子：

    # List of geometric vertices, with (x, y, z, [w]) coordinates, w is optional and defaults to 1.0.
    v 0.123 0.234 0.345 1.0
    v ...
    ...
    # List of texture coordinates, in (u, [v, w]) coordinates, these will vary between 0 and 1. v, w are optional and default to 0.
    vt 0.500 1 [0]
    vt ...
    ...
    # List of vertex normals in (x,y,z) form; normals might not be [unit vectors](https://en.wikipedia.org/wiki/Unit_normal).
    vn 0.707 0.000 0.707
    vn ...
    ...
    # Parameter space vertices in (u, [v, w]) form; free form geometry statement (see below)
    vp 0.310000 3.210000 2.100000
    vp ...
    ...
    # Polygonal face element (see below)
    f 1 2 3
    f 3/1 4/2 5/3
    f 6/4/1 3/5/3 7/6/5
    f 7//1 8//2 9//3
    f ...
    ...
    # Line element (see below)
    l 5 8 1 2 4 9
### 顶点
以字符V开始，后面紧跟着（x,y,z[w])坐标。w是可选的，默认为1.0。某些应用程序通过将红色、绿色和蓝色值放在 x、y 和 z 之后来支持顶点颜色（这排除了指定 w）。颜色值的范围是 0 到 1。

    v -0.117277 -0.973564 0.306907
### 面
顶点索引

    f v1 v2 v3 ....
顶点纹理坐标索引

    f v1/vt1 v2/vt2 v3/vt3 ...
顶点纹理坐标法线索引

    f v1/vt1/vn1 v2/vt2/vn2 v3/vt3/vn3 ...
顶点法线索引

    f v1//vn1 v2//vn2 v3//vn3 ...
参考：

https://en.wikipedia.org/wiki/Wavefront_.obj_file

https://en.wikipedia.org/wiki/Wavefront_.obj_file