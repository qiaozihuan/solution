我第一道真正 AC 的黑题

# 输出立方体
> 对于15%的数据，1<=n,m<=100,没有入射光。

类似 [P1058 [NOIP2008 普及组] 立体图](https://www.luogu.com.cn/problem/P1058)，先定义正方体，**记得把 \\ 写成 \\\\，不然是转义字符** ，再定义画图函数，找该输出的坐标画上去就行了。

输出的高度：（以下 $high[x][y]$ 均表示 $x$ 行 $y$ 列的方块数）
$$\max_{x\in [1,n]\cap y \in [1,m]}{(n-x)*4+5+high[x][y]*8}$$
后面的方块一排后退 $4$ 格高，上面宽 $5$ 格，叠着的方块每个高 $8$ 格。


输出的宽度：
$$\max_{x\in [1,n]\cap y \in [1,m]}{y*8+5+(n-x)*4}$$
堆在一起的方块每个宽 $8$ 格，侧面宽 $5$ 格，后面的方块一排后退 $4$ 格宽。

15pts code：
```cpp
#include<bits/stdc++.h>
using namespace std;
string cube[16]={"",//立方体
"     +-------+",
"    /K\\KKKK'/|",
"   /KK.*'KK/K|",
"  /.KKKK\\K/K/|",
" +-------+K.K|",
" |\\KKKKK/|\\:K|",
" |K\\KKK/K|K*K|",
" |KK\\K/KK|K:\\|",
" |KKKXKKK|K'K+",
" |KK/K\\KK|/K/ ",
" |K/KKK\\K|K/  ",
" |/KKKKK\\|/   ",
" +-------+    "
};
char a[1603][1303],light[6][6];//输出的图和储存输入光线的数组
int high[103][103];//立方体高度
void draw(int x,int y){
	for(int i=1;i<=13;i++)
		for(int j=1;j<=13;j++)
			if(cube[i][j]!=' ')//如果是立方体内
				a[x+i-1][y+j-1]=cube[i][j];//覆盖
}
int main(){
	memset(a,' ',sizeof(a));//全初始化为空格
	int n,m,h=0,w=0,pos;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++){
			scanf("%d",&high[i][j]);
			h=max(h,(n-i)*4+5+high[i][j]*8);//计算输出高度
			w=max(w,j*8+5+(n-i)*4);//计算输出宽度
		}
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			for(int k=1;k<=high[i][j];k++)
				draw(h-((n-i)*4+5+k*8)+1,(j-1)*8+5+(n-i-1)*4);//画到相应的位置，因为按顺序来画，所以刚好可以覆盖被挡住的
	scanf("\n%c%c%c\n%c%c%c\n%c%c%c",&light[1][1],&light[1][2],&light[1][3],&light[2][1],&light[2][2],&light[2][3],&light[3][1],&light[3][2],&light[3][3]);//输入光线位置，但这里不处理
	for(int i=1;i<=h;i++){
		pos=w;
		while(pos>=1&&a[i][pos]==' ')
			pos--;
		for(int j=1;j<=pos;j++)
			printf("%c",a[i][j]);
		if(i!=h)
			printf("\n");
	}
	return 0;
}
```
# 光线
先定义如何叠加颜色（十分原始，懒得改了）。
```cpp
void addcolorr(int x,int y){//叠加红色
	if(a[x][y]=='K')
		a[x][y]='R';
	if(a[x][y]=='G')
		a[x][y]='Y';
	if(a[x][y]=='B')
		a[x][y]='P';
	if(a[x][y]=='C')
		a[x][y]='W';
}
void addcolorg(int x,int y){//叠加绿色
	if(a[x][y]=='K')
		a[x][y]='G';
	if(a[x][y]=='R')
		a[x][y]='Y';
	if(a[x][y]=='B')
		a[x][y]='C';
	if(a[x][y]=='P')
		a[x][y]='W';
}
void addcolorb(int x,int y){//叠加蓝色
	if(a[x][y]=='K')
		a[x][y]='B';
	if(a[x][y]=='R')
		a[x][y]='P';
	if(a[x][y]=='G')
		a[x][y]='C';
	if(a[x][y]=='Y')
		a[x][y]='W';
}
void addcolor(int x,int y,char c){//合并，方便调用
	if(c=='R')
		addcolorr(x,y);
	if(c=='G')
		addcolorg(x,y);
	if(c=='B')
		addcolorb(x,y);
}
```
根据样例，可以看出，正方体要输出最多可以分为 12 个块（3 个面，一个面 4 个部分），此处面叫做 $way$，块叫 $block$：
```cpp
string way[16]={"",
"     000000000",
"    0202222000",
"   02200022030",
"  002222020300",
" 0000000003030",
" 0011111000030",
" 0101110103030",
" 0110101103000",
" 0111011103030",
" 011010110030 ",
" 01011101030  ",
" 0011111000   ",
" 000000000    "
};
string block[16]={"",
"     000000000",
"    0201111000",
"   02200044010",
"  003333040100",
" 0000000001040",
" 0011111000040",
" 0201110402040",
" 0220104402000",
" 0222044402030",
" 022030440030 ",
" 02033304030  ",
" 0033333000   ",
" 000000000    "
};
```
（$0$ 代表不属于任何一个块，但存在。）

因此需要改一下 draw 函数：
```cpp
struct face{
	int way,block,x,y,h;//记录某个位置属于第x行y列h格高way面block块
/*
way:
    +-------+
   /2\2222'/|
  /22.*'22/3|
 /.2222\2/3/|
+-------+3.3|
|\11111/|\:3|
|1\111/1|3*3|
|11\1/11|3:\|
|111X111|3'3+
|11/1\11|/3/
|1/111\1|3/
|/11111\|/
+-------+
block:
    +-------+
   /2\1111'/|
  /22.*'44/1|
 /.3333\4/1/|
+-------+1.4|
|\11111/|\:4|
|2\111/4|2*4|
|22\1/44|2:\|
|222X444|2'3+
|22/3\44|/3/
|2/333\4|3/
|/33333\|/
+-------+
*/
}type[1603][1303];
```
```cpp
void draw(int x,int y,int rx,int ry,int rh){
	for(int i=1;i<=13;i++)
		for(int j=1;j<=13;j++){
			if(cube[i][j]!=' '){
				a[x+i-1][y+j-1]=cube[i][j];
				type[x+i-1][y+j-1]={way[i][j]-'0',block[i][j]-'0',rx,ry,rh};//增加的话
			}
		}
}
```

再记录 $x$ 行 $y$ 列 $h$ 格高的立方体在输出图的数组上有哪些点：
```cpp
vector<pair<int,int>>v[103][103][103];
```
```cpp
for(int i=1;i<=h;i++)
		for(int j=1;j<=w;j++)
			v[type[i][j].x][type[i][j].y][type[i][j].h].push_back(make_pair(i,j));//反过去统计就行了
```
## 正中间
最简单，不会发生任何遮挡，直接判断 $way$ 是否等于 $2$。
```cpp
/*                                    
***                                   
*X*                                   
***                                   
*/                                    
for(int i=1;i<=h;i++)                 
	for(int j=1;j<=w;j++)             
		if(type[i][j].way==2)         
			addcolor(i,j,light[2][2]);
```
## 上 / 下 / 左 / 右方
**（以下都以右方的光线为例）**

比较麻烦，如图：（蓝色是目标物，红色是遮挡物）

![挂了](https://asdf123asdf123asdf123.github.io/image-host/立体图图片/cover.png)

假设 $x$ 行 $y+1$ 列 $h$ 及以下的立方体都被挡住了，那么 $x$ 行 $y$ 列最高的被完全挡住的就是第 $\max(h-1,high[x][y+1]-1)$ 个。

**但这还不对！**

![挂了](https://asdf123asdf123asdf123.github.io/image-host/立体图图片/coverside.png)

如果 $x$ 行 $y+1$ 列完全挡了 $h$ 个，那么$x$ 行 $y$ 列第 $h$ 个虽然不完全被挡，但右方对应的面不被更新。

不同方向要更新的面：
- 上：上。
- 下：上、前。
- 左：上。
- 右：上、右。

some code：
```cpp
/*
*X*
***
***
*/
for(int i=1;i<=n;i++)
	for(int j=1;j<=m;j++)
		for(int k=1;k<=high[i][j];k++){
			pre[i][j]=max(pre[i-1][j]-1,high[i][j]);//pre数组用于记录遮挡几个（但我还包括了它本身，我认为方便一点）
			if(pre[i-1][j]-1>=k)
				continue;
			for(int kk=0;kk<v[i][j][k].size();kk++){
				int xx=v[i][j][k][kk].first,yy=v[i][j][k][kk].second;
				if(type[xx][yy].way==2)
					addcolor(xx,yy,light[1][2]);
			}
		}
/*
***
X**
***
*/
for(int i=1;i<=n;i++)
	for(int j=1;j<=m;j++)
		for(int k=1;k<=high[i][j];k++){
			pre[i][j]=max(pre[i][j-1]-1,high[i][j]);
			if(pre[i][j-1]-1>=k)
				continue;
			for(int kk=0;kk<v[i][j][k].size();kk++){
				int xx=v[i][j][k][kk].first,yy=v[i][j][k][kk].second;
				if(type[xx][yy].way==2)
					addcolor(xx,yy,light[2][1]);
			}
		}

/*
***
**X
***
*/
for(int i=n;i>=1;i--)//注意枚举顺序！
	for(int j=m;j>=1;j--)
		for(int k=1;k<=high[i][j];k++){
			pre[i][j]=max(pre[i][j+1]-1,high[i][j]);
			if(pre[i][j+1]-1>=k)
				continue;
			for(int kk=0;kk<v[i][j][k].size();kk++){
				int xx=v[i][j][k][kk].first,yy=v[i][j][k][kk].second;
				if(type[xx][yy].way==3&&pre[i][j+1]>=k)//挡住了面就也跳过
					continue;
				if(type[xx][yy].way!=1)
					addcolor(xx,yy,light[2][3]);
			}
		}
/*
***
***
*X*
*/
for(int i=n;i>=1;i--)//注意枚举顺序！
	for(int j=m;j>=1;j--)
		for(int k=1;k<=high[i][j];k++){
			pre[i][j]=max(pre[i+1][j]-1,high[i][j]);
			if(pre[i+1][j]-1>=k)
				continue;
			for(int kk=0;kk<v[i][j][k].size();kk++){
				int xx=v[i][j][k][kk].first,yy=v[i][j][k][kk].second;
				if(type[xx][yy].way==1&&pre[i+1][j]>=k)
					continue;
				if(type[xx][yy].way!=3)
					addcolor(xx,yy,light[3][2]);
			}
		}
```
## 四面八方
> 对于40%的数据，1<=n,m<=100,入射光只有一束，且入射方向一定是东南方。

结果东南方是最难的……

直接上图上代码吧，不好解释：（感谢 3D one 在线像素模式）

| 图 | 类型 |
| :-----------: | :-----------: |
| ![挂了](https://asdf123asdf123asdf123.github.io/image-host/立体图图片/over.png) | 1. 完全遮挡。 |
| ![挂了](https://asdf123asdf123asdf123.github.io/image-host/立体图图片/hoverside.png) | 2. 两边挡一些。 |
| ![挂了](https://asdf123asdf123asdf123.github.io/image-host/立体图图片/hoverlside.png) | 3. 挡完前面。 |
| ![挂了](https://asdf123asdf123asdf123.github.io/image-host/立体图图片/overlside.png) | 4. 不仅挡完前面，还挡上面。 |
| ![挂了](https://asdf123asdf123asdf123.github.io/image-host/立体图图片/hoverrside.png) | 5. 挡完右面。 |
| ![挂了](https://asdf123asdf123asdf123.github.io/image-host/立体图图片/overrside.png) | 6. 不仅挡完右面，还挡上面。 |
code：
```cpp
/*
***
***
**X
*/
for(int i=n;i>=1;i--)//注意枚举顺序！
	for(int j=m;j>=1;j--)
		for(int k=1;k<=high[i][j];k++){
			pre[i][j]=max(pre[i+1][j+1]-1,high[i][j]);//注意直接像对角线一样转移
			if(pre[i+1][j+1]-1>=k)//图1
				continue;
			set<pair<int,int>>rule;//加进去的表示被挡的
			if(pre[i+1][j+1]>=k){//图2
				rule.insert(make_pair(1,3));
				rule.insert(make_pair(1,4));
				rule.insert(make_pair(3,2));
				rule.insert(make_pair(3,3));
			}
			if(pre[i+1][j]-1>=k){//图4
				rule.insert(make_pair(2,2));
				rule.insert(make_pair(2,3));
			}
			if(pre[i][j+1]-1>=k){//图6
				rule.insert(make_pair(2,1));
				rule.insert(make_pair(2,4));
			}
			if(pre[i+1][j]>=k){//图3
				rule.insert(make_pair(1,1));
				rule.insert(make_pair(1,2));
				rule.insert(make_pair(1,3));
				rule.insert(make_pair(1,4));
			}
			if(pre[i][j+1]>=k){//图5
				rule.insert(make_pair(3,1));
				rule.insert(make_pair(3,2));
				rule.insert(make_pair(3,3));
				rule.insert(make_pair(3,4));
			}
			for(int kk=0;kk<v[i][j][k].size();kk++){
				int xx=v[i][j][k][kk].first,yy=v[i][j][k][kk].second;
				pair<int,int>pp=make_pair(type[xx][yy].way,type[xx][yy].block);
				if(rule.find(pp)==rule.end())//如果没被挡
					addcolor(xx,yy,light[3][3]);
			}
		}
```
其它的要简单一点：
- 右下（东南方）：上、前、右。
- 左下：上、前。
- 右上：上、右。
- 左上：上。

~~乱猜~~认真思考一下就可以想出其它方向的代码：
```cpp
/*
X**
***
***
*/
for(int i=1;i<=n;i++)
	for(int j=1;j<=m;j++)
		for(int k=1;k<=high[i][j];k++){
			pre[i][j]=max(pre[i-1][j-1]-1,high[i][j]);
			if(pre[i-1][j-1]-1>=k)
				continue;
			set<pair<int,int>>rule;
			rule.insert(make_pair(1,1));
			rule.insert(make_pair(1,2));
			rule.insert(make_pair(1,3));
			rule.insert(make_pair(1,4));
			rule.insert(make_pair(3,1));
			rule.insert(make_pair(3,2));
			rule.insert(make_pair(3,3));
			rule.insert(make_pair(3,4));
			if(pre[i-1][j]-1>=k){
				rule.insert(make_pair(2,1));
				rule.insert(make_pair(2,4));
			}
			if(pre[i][j-1]-1>=k){
				rule.insert(make_pair(2,2));
				rule.insert(make_pair(2,3));
			}
			for(int kk=0;kk<v[i][j][k].size();kk++){
				int xx=v[i][j][k][kk].first,yy=v[i][j][k][kk].second;
				pair<int,int>pp=make_pair(type[xx][yy].way,type[xx][yy].block);
				if(rule.find(pp)==rule.end())
					addcolor(xx,yy,light[1][1]);
			}
		}
/*
**X
***
***
*/
for(int i=1;i<=n;i++)//注意枚举顺序！
	for(int j=m;j>=1;j--)
		for(int k=1;k<=high[i][j];k++){
			pre[i][j]=max(pre[i-1][j+1]-1,high[i][j]);
			if(pre[i-1][j+1]-1>=k)
				continue;
			set<pair<int,int>>rule;
			rule.insert(make_pair(1,1));
			rule.insert(make_pair(1,2));
			rule.insert(make_pair(1,3));
			rule.insert(make_pair(1,4));
			if(pre[i-1][j+1]>=k){
				rule.insert(make_pair(3,3));
				rule.insert(make_pair(3,4));
			}
			if(pre[i-1][j]-1>=k){
				rule.insert(make_pair(2,1));
				rule.insert(make_pair(2,2));
			}
			if(pre[i][j+1]-1>=k){
				rule.insert(make_pair(2,3));
				rule.insert(make_pair(2,4));
			}
			if(pre[i][j+1]>=k){
				rule.insert(make_pair(3,1));
				rule.insert(make_pair(3,2));
				rule.insert(make_pair(3,3));
				rule.insert(make_pair(3,4));
			}
			for(int kk=0;kk<v[i][j][k].size();kk++){
				int xx=v[i][j][k][kk].first,yy=v[i][j][k][kk].second;
				pair<int,int>pp=make_pair(type[xx][yy].way,type[xx][yy].block);
				if(rule.find(pp)==rule.end())
					addcolor(xx,yy,light[1][3]);
			}
		}
/*
***
***
X**
*/
for(int i=n;i>=1;i--)
	for(int j=1;j<=m;j++)
		for(int k=1;k<=high[i][j];k++){
			pre[i][j]=max(pre[i+1][j-1]-1,high[i][j]);
			if(pre[i+1][j-1]-1>=k)
				continue;
			set<pair<int,int>>rule;
			rule.insert(make_pair(3,1));
			rule.insert(make_pair(3,2));
			rule.insert(make_pair(3,3));
			rule.insert(make_pair(3,4));
			if(pre[i+1][j-1]>=k){
				rule.insert(make_pair(1,2));
				rule.insert(make_pair(1,3));
			}
			if(pre[i+1][j]-1>=k){
				rule.insert(make_pair(2,3));
				rule.insert(make_pair(2,4));
			}
			if(pre[i][j-1]-1>=k){
				rule.insert(make_pair(2,1));
				rule.insert(make_pair(2,2));
			}
			if(pre[i+1][j]>=k){
				rule.insert(make_pair(1,1));
				rule.insert(make_pair(1,2));
				rule.insert(make_pair(1,3));
				rule.insert(make_pair(1,4));
			}
			for(int kk=0;kk<v[i][j][k].size();kk++){
				int xx=v[i][j][k][kk].first,yy=v[i][j][k][kk].second;
				pair<int,int>pp=make_pair(type[xx][yy].way,type[xx][yy].block);
				if(rule.find(pp)==rule.end())
					addcolor(xx,yy,light[3][1]);
			}
		}
```
# 完整[代码](https://www.luogu.com.cn/paste/ynr0xtoi)
本来还需优化的，但反正开 O2 也能过，就算了。

有少量注释（做题时打的，不然我自己都搞不清楚）。
