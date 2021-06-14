# 一、shader入门-初识Shader

##### Shader分为两类
- 顶点Shader
- 像素Shader

######  像素Shader在DirectX中叫做 Pixel Shader，在OpenGL中叫Fragment Shader,也就是常说的片元Shader
---
##### Shader编程语言
- 基于OpenGL的OpenGL Shading Language，简称GLSL。
- 基于DirectX的High Level Shading Language,简称HLSL。
- 还有NVIDIA公司的C for Graphic，简称Cg语言。
######  Unity Shader严格来说并不是传统上的Shader,而是Unity自身封装后的一种便于书写的Shader，又称为ShaderLab。
---
##### Unity中有3种Shader（其实就是三种不同的写法）：

- Surface Shaders 表面着色器
- Vertex/Fragment Shaders 顶点/片断着色器
- Fixed Function Shaders 固定管线着色器
######  Surface Shader其实就是Unity对Vertex/Fragment Shader的又一层包装，以使Shader的制作方式更符合人类的思维模式，同时可以以极少的代码来完成不同的光照模型与不同平台下需要考虑的事情。
######  Fixed Function Shaders已经被淘汰
---
##### 材质与shader的关系
- 材质是shader的载体
- 一个Shader可以与无数个材质关联。
- 一个材质同一时刻只能关联于一个Shader。（为什么说是同一时刻，因为我们可以通过代码去动态改变材质所关联的Shader）
- 材质可以赋与模型，但是Shader不行。
- 材质就像是Shader的实例，每个材质都可以参数不一样呈现不同的效果，但是当Shader改变时，关联它的所有材质都会相应的改变。
---
##### Shader基本结构

```
Shader "Unlit/NewUnlitShader"
{
    Properties
    {
    }
    
    SubShader
    {
        Pass
        {
        }
    }
    
    fallBack "Diffuse"
    
    CustomEditor "EditorName"
}
```
从整体来看的话，大致是这样的一个框架结构：

###### Shader "name" { [Properties] SubShaders [FallBack] [CustomEditor] }
其中[]方括号表示的是可选，意思就是说在Shader中可以没有它，只要不需要的话不加也是没有问题的

- Shader "name"
> 这个表示shader的路径；如果我们把路径名称放在Hidden下面的话，比如：
Shader "Hidden/TA/MyFirstShader"
则表示在材质面板中隐藏此Shader,你将无法通过材质下拉列表中找到它。这在做一些不需暴露的Shader时很有用处，可以使Shader下拉列表更精简整洁。
- Properties
> 属性，材质球面板中显示的贴图和一些参数什么的都是在此Properties中进行定义设置的，内容必须写在Properties后的{}内
- SubShaders
> 每个Shader中都可以包含多个SubShader，不可以没有，必须至少有一个，因为当前Shader的核心算法实现就是在SubShader中来实现的。在加载Shader时，Unity将遍历所有SubShader列表，并最终选择用户机器支持的第一个。
- FallBack
> 就是备胎的意思，有的时候我们写的Shader难免在一些机器上会出现不支持的问题（最终呈现的就是显示成粉红色），而这个时候我们只要添加了FallBack，并且在后面的双引号内写上了其它Shader的有效路径名称，那么在碰到不支持的硬件时这个Shader就会自动切换成FallBack内的Shader，如果FallBack内的Shader也不支持呢，那就继续从FallBack内的Shader中再找FallBack。。。。
- CustomEditor
> 自定义界面，也就是说我们可以通过这个功能来自由定义材质面板的显示结果，它可以改写Properties中定义的显示方式。
# 二、Shader入门-Shader语法
### Properties
> 属性的写法有个通用的格式：
> 
> [Attribute]_Name ("Display Name",Type) = Default Value

- Attribute
> 属性标记，就是Unity内置的几个属性标记关键字，用于对当前这条属性进行一些特殊的处理.
> 此标记不是必选项，可以不添加，同时一条属性上也可以有多条属性标记。

- _Name
> 属性的名称，也就是变量名，在Shader的CG代码中就是通过这个名称来调用此属性内容的，在外部利用脚本调用时也是这个名称，所以一定要用英文。
> 在名称前一定要加上下划线，否则会出现编绎错误！
>
> 关于此变量名，有一点很重要！
> 就是如果此Shader有FallBack的话，一定要将此Shader中的变量名与FallBack中的变量名保持一致，否则会出现FallBack后原有的属性值获取不到的情况!
- Display Name:
> 显示在材质面板上的名称，主要起到说明解释的作用，可中文

- Type
> 属性的类型，常用的有以下几种：
> 
> - Color 颜色
> - Int 整数
> - Float 浮点数
> - Vector 四维数
> - 2D 纹理
> - 3D 纹理
> - Cube 立方体纹理
> 
>每条属性是什么，以及在材质面板上应该显示什么都是由此类型来决定的
> 
- Default Value
> 默认值，当第一次指定此Shader时，或者在材质面板上执行Reset时，属性的值会自动恢复到默认值，不同的类型具体写法也不太一样

示例

```
 Properties
    {
        _Color1("我是Color", Color) = (1,1,1,1)
        //当给颜色添加了HDR后，则在材质面板中的颜色上会显示HDR的字样。
        //HDR可以使颜色亮度的值超过1，通过这个值可以配合镜头Bloom效果做出物体泛光的视觉效果。
        [HDR]_Color2("Color", Color) = (1,1,0,1)
        _Int("我是Int", Int) = 1
        _Float1("我是Float", Float) = 0.5
        //很常用的一种属性标记，主要是用来将浮点数限制在一个可以通过滑动条来选择的一个区间。
        //将此属性中原有的Float替换成Range (Min,Max)即可，Min=最小值，Max=最大值。
        _Float2("我是Float", Range( 0 , 1)) = 0.5
        _Vector("我是Vector", Vector) = (0,0,0,0)
        //2D纹理的默认值有以下几种：white black gray bump
        //如果不设置默认值，即=""{}，则其实与="gray"{}相同。
        //当设置了默认值后，Shader内部会自动调用Unity内部准备的一张小图片，white就是纯白色,black就是纯黑色，gray就是灰色图，bump就是法线图。
        _MainTex1("我是2D纹理", 2D) = "white" {}
        //3D纹理主要用在查找表或者体积数据上，默认值与2D的不同，不管如何设置都只会显示为灰色图。
        _MainTex2("我是3D纹理", 3d) = "" {}
        //Cubemap是一个由六个独立的正方形纹理组成的集合，它将多个纹理组合起来映射到一个单一纹理。
        _MainTex3("我是Cube纹理", CUBE) = "" {}
    }
```
### Pass
> Pass的意思就是渲染一次模型！具体要怎么渲染就需要在Pass中添加Cg/HLSL代码片断来实现了，这段代码片断是由CGPROGRAM开始，由ENDCG结束
###### 对应的代码结构

```
Shader "Unlit/MyFirstShader"
{
	Properties
	{
	}
	
	SubShader
	{
		Pass
		{
			CGPROGRAM
			#pragma vertex vert
			#pragma fragment frag
			ENDCG
		}
	}	
}
```
> #pragma是Unity内置的编绎指令用的命令，在Pass中我们就利用此命令来声明所需要的顶点着色器与片断着色器。

- #pragma vertex name
> 定义顶点着色器为name,通常情况下会起名为vert。

- #pragma fragment name
> 定义片断着色器为name,通常情况下会起名为frag。
- 顶点色着色器
> 顶点着色器就是处理顶点的着色器，每个顶点都会执行一次顶点着色器。
> 对应的代码片段

```
float4 vert (float4 vertex:POSITION):SV_POSITION
{
    return UnityObjectToClipPos(vertex);
}
```
1. 顶点着色器函数的名称，在上面我们已经指定了顶点着色器的名称就是vert，所以这里我们必须要用vert作为名称。
1. 其中float4 vertex是我们自己定义的一个四维向量，名字叫vertex（名字可以随便起），仅仅定义一个四维向量并不能使它拥有模型的顶点信息，所以这里我们需要为它指定一个语义——POSITION，POSITION就是代表着模型的顶点位置信息。此时变量vertex就表示着我们模型的顶点位置。
1. 在顶色着色器中最主要的事情就是将顶点从模型坐标转换到裁剪坐标（说白了就是将模型显示在二维显示器上时需要做的一些矩阵转换）。Unity已经有现成的命令，只需调用UnityObjectToClipPos即可，后面括号中加上我们的顶点位置变量就可以了。
1. 然后呢，在后面片断着色器中我们需要顶点着色器中的输出结果，所以需要加上return来将转换后的顶点返回，float4就是用来定义我们返回的是四维向量。
1. 经过变换后返回的顶点位置，我们也需要利用语义来标记一下，以便片断着色器可以知道哪个是从顶点着色器输出过来的顶点位置信息。所以我们在函数的后面加上: SV_POSITION。
1. 简单地说POSITION语义是用于顶点着色器，用来指定模型的顶点位置，是在变换前的顶点的本地空间坐标。SV_POSITION语义则用于像素着色器，用来标识经过顶点着色器变换之后的顶点坐标。
1. 在顶点着色器中处理顶点时，我们首先需要获取到模型的顶点数据（比如顶点位置、法线信息、顶点颜色等等），那么这些数据都是直接存储在模型中的，我们在Shader中只需要通过标识语义就可以自动获得。

### 片断着色器
> 片断着色器也被称作像素着色器，主要是处理最终显示在屏幕上的像素结果。
> 经过顶点着色器的处理，得到了最终显示在屏幕上的顶点矩阵，内部会自动进行插值计算，以获得当前模型的所有片断像素，然后每个像素都会执行一次片断着色器，得到最终每个像素的颜色值。
> 片段着色器的代码结构

```
fixed4 _Color;
fixed4 frag (v2f i) : SV_Target
{
    return _Color;
}
```
1. frag片断着色器的函数名，其v2f i是顶点着色器向片断着色器传递的结构体。
1. 在Cg/HLSL中使用Properties中的变量前还需要在Cg/HLSL中再重新声明一次，名称要求一致。float、half、fixed，这三都是浮点数的表示，只是分别对应的精度不一样，主要用此可以进行更进一步的优化。
1. 直接返回_Color,也就是直接返回我们在材质面板中定义的颜色。
1. SV_TARGET是系统值，表示该函数返回的是用于下一个阶段输出的颜色值，也就是我们最终输出到显示器上的值。
2. 顶点着色器与片断着色器的执行并不是1:1的，举个例子，一个三角面片，只有三个顶点，顶点着色器只需执行3次，而片断着色器由最终的像素数来决定，执行几百上千都是很正常的。所以从性能的角度来考虑，要尽量把计算放在顶点着色器中去执行。其次在片断着色器中也要尽量的简化算法，节省开支。

### 结构体

### 自定义函数

### Cg/HLSL中的数据类型
> 在Shader中，我们在Properties中定义的变量是为了在材质面板中显示并方便我们调节，如果要在Cg/HLSL中使用的话就必须要重新声明一次（要求命名一样）。

Cg/HLSL中的几种常见数据类型：

- float/half/fixed（三个都是浮点数，只是精度不一样而已）
- integer（整型）
- sampler2D（2D纹理）
- samplerCUBE（3D纹理）


- float  
> 高精度类型，32位，通常用于世界坐标下的位置，纹理UV，或涉及复杂函数的标量计算，如三角函数、幂运算等。
> 
- half  
> 中精度类型，16位，数值范围为[-60000,+60000]，通常用于本地坐标下的位置、方向向量、HDR颜色等。
> 
- fixed  
> 低精度类型，11位，数值范围为[-2,+2],通常用于常规的颜色与贴图，以及低精度间的一些运算变量等。
 

> 在PC平台不管你Shader中写的是half还是fixed，统统都会被当作float来处理。half与fixed仅在一些移动设备上有效。
>
> 比较常用的一个规则是，除了位置和坐标用float以外，其余的全部用half。主要原因也是因为大部分的现代GPU只支持32位与16位，也就是说只支持float和half，不支持fixed。

- sampler2D、sampler3D与samplerCUBE
> 纹理，默认情况下在移动平台纹理会被自动转换成低精度的纹理类型，如果需要中精度的或者高精度的需要用以下方式来声明：
> 
> sampler2D_half(中精度2D纹理)
> 
> sampler2D_float(高精度2D纹理)
> 
> sampler3D_half(中精度3D纹理)
> 
> sampler3D_float(高精度3D纹理)
> 
> samplerCUBE_halft(中精度立方体纹理)
> 
> samplerCUBE_float(高精度立方体纹理)


# 三、shader入门-渲染管线
> 图形渲染管线之所以被叫做管线，就是因为它和一根管子的概念很像，我们可以理解为这根管子的末端连接的是我们最终的显示屏幕，管子的起始端连接的是我们的原始素材。

> 这根管子从头到尾大致流程可以分为以下三个大阶段（概念上）：
>

- 应用程序阶段（The Application Stage）  
就是我们的原始素材准备阶段，包括我们的模型、贴图、相机和光源等，经过这个阶段会将所有素材转换成渲染图元并提交到下一阶段中（几何阶段）。

- 几何阶段（The Geometry Stage）  
主要是对上一阶段中传过来的数据进行顶点上的加工处理，包括各种矩阵转换与顶点着色等，最终处理完后会输出屏幕空间的二维顶点坐标、顶点着色等信息，并再提交到下一阶段（光栅化阶段）。

- 光栅化阶段（The Rasterizer Stage）  
经过几何阶段处理完后输送到光栅化阶段，从像素级别上对每个像素进行加工处理，最终显示于屏幕上。


对应的代码结构：

```
Shader "Unlit/NewUnlitShader 2"
{
    Properties
    {
        _MainTex ("Texture", 2D) = "white" {}
    }
    SubShader
    {
        Tags { "RenderType"="Opaque" }
        LOD 100

        Pass
        {
            CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            // make fog work
            #pragma multi_compile_fog

            #include "UnityCG.cginc"
            
            //应用程序阶段的结构体
            struct appdata
            {
                float4 vertex : POSITION;
                float2 uv : TEXCOORD0;
            };

            //顶点着色传递给片断着色器的结构体
            struct v2f
            {
                float2 uv : TEXCOORD0;
                UNITY_FOG_COORDS(1)
                float4 vertex : SV_POSITION;
            };

            sampler2D _MainTex;
            float4 _MainTex_ST;

            v2f vert (appdata v)
            {
                v2f o;
                o.vertex = UnityObjectToClipPos(v.vertex);
                o.uv = TRANSFORM_TEX(v.uv, _MainTex);
                UNITY_TRANSFER_FOG(o,o.vertex);
                return o;
            }

            fixed4 frag (v2f i) : SV_Target
            {
                // sample the texture
                fixed4 col = tex2D(_MainTex, i.uv);
                // apply fog
                UNITY_APPLY_FOG(i.fogCoord, col);
                return col;
            }
            ENDCG
        }
    }
}

```

