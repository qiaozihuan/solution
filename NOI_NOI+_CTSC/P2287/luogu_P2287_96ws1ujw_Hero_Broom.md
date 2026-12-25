[P2287 \[HNOI2004\] 最佳包裹 题目链接](https://www.luogu.com.cn/problem/P2287)

## 题目大意

给定 $n$（$4 \leq n \leq 100$）个点，求三维凸包。

## 题解

### 思路

~~不难发现~~这道题的数据范围很小，于是考虑暴力~~其实是不会高级的算法~~，具体要分几个步骤。我们可以一一枚举这些点构成的所有三角形，若其他点都在这个三角形的一侧，那么这个三角形就肯定是凸包的一部分。

1. 首先将所有输入的点微小抖动一下，这样是为了防止出现四点共面然后 [WA](https://www.luogu.com.cn/record/242836511)。如果加上了这些抖动，那么就可以使这些点不共面。注意是**微小**抖动，如果抖得太过答案就会有误差了。具体的实现方法就是给每个点的坐标加上一个微小的随机数，注意用 `rand()` 前先 `srand(time(0))` 一下，具体代码如下：

```cpp
const double eps=1e-12;
double rand_eps(){
	return (rand()*1.0/RAND_MAX-0.5)*eps;
}
```

2. 枚举每个三角形。假设现在枚举到了 $\triangle ABC$，设 $\vec{n}$ 为面 $ABC$ 法向量，则 $\vec{v} = \overrightarrow{AB} \times \overrightarrow{AC}$ 得到。接下来枚举剩余的点，假设现在枚举到了点 $D$，我们要判断点 $D$ 在 $\triangle ABC$ 的哪一侧，则可以通过 $\vec{v} \cdot \overrightarrow{AD}$ 的符号来判断。如果枚举过程中结果既出现了正也出现了负，那么 $\triangle ABC$ 两侧都有点。

3. 如果 $\triangle ABC$ 只有一侧有点，那么我们便可以将这个三角形的面积加到答案里了。三角形的面积 $S_{\triangle ABC} = \frac{| \vec{v} |}{2}$。

4. 最后输出答案即可。

最后还有一些注意的事项：

1. `eps` 要取得足够小，尽量 $10^{-10}$ 以下；

2. 别忘了用 `double`。（我写的时候老是习惯写 `int`）

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const double eps=1e-12;
double rand_eps(){
	return (rand()*1.0/RAND_MAX-0.5)*eps;
}
struct point{//点结构体
	double x,y,z;
	void con(double _x,double _y,double _z){
		x=_x,y=_y,z=_z;
	}
}; 
struct vector3{//三维向量结构体
	double x,y,z;
	vector3(){}
	vector3(double _x,double _y,double _z):x(_x),y(_y),z(_z){}
	vector3(point a,point b){
		x=b.x-a.x;
		y=b.y-a.y;
		z=b.z-a.z;
	}
	vector3 operator - () const {return vector3(-x,-y,-z);}
	vector3 operator + (const vector3 a) const {return vector3(x+a.x,y+a.y,z+a.z);}//加
	vector3 operator - (const vector3 a) const {return vector3(x-a.x,y-a.y,z-a.z);}//减
	double operator * (const vector3 a) const {return (x*a.x+y*a.y+z*a.z);}//点乘
	vector3 operator ^ (const vector3 a) const {
		return vector3((y*a.z-z*a.y),(z*a.x-x*a.z),(x*a.y-y*a.x));
	}//叉乘，返回值也为一个三维向量
	double len() const {return sqrt(x*x+y*y+z*z);}//模长
};

int n;
double x,y,z,ans;
point p[1010];
bool flag1,flag2;

int main(){
	srand(time(0));
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%lf%lf%lf",&x,&y,&z);
		x+=rand_eps(),y+=rand_eps(),z+=rand_eps();//微小扰动
		p[i].con(x,y,z);
	}
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			for(int k=j+1;k<=n;k++){
				vector3 v=(vector3(p[i],p[j])^vector3(p[i],p[k]));//法向量
				flag1=flag2=0;
				for(int l=1;l<=n;l++){
					if(l==i||l==j||l==k) continue;
					double tmp=(vector3(p[i],p[l])*v);//点乘计算
					if(tmp>0) flag1=1;
					else flag2=1;
				}
				if(!(flag1&&flag2)) ans+=v.len()/2;//如果只有一个flag为1，也就是只有一侧有点，就更新ans
			}
		}
	}
	printf("%.6lf\n",ans);
	return 0;
}
```
