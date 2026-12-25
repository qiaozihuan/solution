## 算法介绍
这是由李超发明的，一种线段树的变体（大概算吧）。  
主要可以维护一个平面上若干条线段中“最高”的那条。

## 算法思想
就以先模板题为例吧。  

很显然，因为查询给出的是 $x$ 的范围，所以以 $x$ 为锚点思考。  

不难得到第一个思路：对于每个 $x$ 坐标，维护这一点当前 $y$ 值最大的线段编号。  
这样的思路非常好想，先定义一个结构体表示线段，然后每次插入线段时都不用存，直接从 $x_0$ 到 $x_1$ 用斜率算出 $y$ 值更新就好了。  
但是显然复杂度是 $O(nx)$ 的，直接 T 飞。  

所以考虑优化，这就引出李超树了：    
很明显，现在的主要问题出在区间修改，如果能有一个数据结构，非常擅长应对各种各样的区间修改的话，应该就能优化复杂度了，于是我们不难想到**线段树**。

要大胆 DIY 线段树，最重要的是考虑 **lazytag** 的设置，以及上传下推的维护。首先对于这道题，因为要求的是编号，但比较只能比较 $y$ 坐标，所以显然要存 `pair`。  
接下来考虑如何更新：  
首先令区间 $[l,r]$ 存的值是 $x=\frac{l+r}{2}$ 点上的 $y$ 坐标最大的线段编号。  

接下来假设现在插入的线段为 $l$，其在点 $x=x_0$ 位置的 $y$ 值定为 $l(x_0)$。那么很显然，如果 $l$ 比当前点的 lazytag 优，先交换。为什么是交换？因为**劣的那条线段仍然有可能能够更新左右端点的最优值**。  
然后我们考虑劣的那条线段什么时候有可能更新左右端点，看图：
![](https://cdn.luogu.com.cn/upload/image_hosting/t4tv7w6c.png)
蓝线在正中间劣于黑线，但在右子区间的正中间优于黑线。  
我们发现，这是因为蓝线与黑线在右子区间出现了交点，于是两线的上下位置发生了颠倒，蓝线就优了。  
并且，简单思考就可以发现，因为至多有一个交点，所以左子区间和右子区间也至多有一个要更新。  
问题在于如何判交点，但这根本不是问题，这里给两个方法：  
1. 用两条线段的解析式解方程解出交点位置
2. 判断正中点的上下关系与两侧的上下关系，例如：上图中在正中点黑在蓝上，而最右侧黑在蓝下，说明有交点。（这是我更喜欢的写法，因为好写，而且没有精度问题）

更新就是这样，至于其他的部分，和普通的线段树几乎没区别，有必要的细节有在代码里给出了。  

复杂度和普通线段树是一样的。  

## Talk is cheap,show me the code
```cpp
#include<bits/stdc++.h>
#define pl p<<1
#define pr p<<1|1
#define tp tr[p]
#define mid (l+r>>1)
#define int __int128
#define pdi pair<double,int>
#define max(a,b) (a>b?a:b)
using namespace std;

const int N=100005;
const int MOD1=39989;
const int MOD2=1e9;
const int inf=0x7f7f7f7f;
const long double eps=1e-9;

int n,lastans,cnt;

void read(int &res){res=0;char c=getchar();int f=1;while(c<48||c>57){if(c=='-')f=-1;c=getchar();}while(c>47&&c<58)res=(res<<3)+(res<<1)+(c^48),c=getchar();res*=f;}
void write(int a){if(!a){putchar('0');putchar('\n');return;}if(a<0){putchar('-');a=-a;}int l=0;char c[50];while(a){c[++l]=(a%10)^48;a/=10;}while(l)putchar(c[l--]);putchar('\n');}
struct segm{							//线段结构体
	long double k,b;
	int s,e;						//起始点 终止点
	long double operator()(long double x){	//重载括号 计算函数值
		if(s<=x&&x<=e)
			return k*x+b;
		return -inf;
	}
}ss[N+11];

int tr[4*MOD1];

int cmp(long double a,long double b){if(a-b>eps)return 1;if(b-a>eps)return -1;return 0;}			//带精度误差的比较

pdi _max(pdi a,pdi b){
	if(cmp(a.first,b.first)==1)return a;
	if(cmp(a.first,b.first)==-1)return b;
	return (a.second<b.second?a:b);
}

pdi ___max(pdi a,pdi b,pdi c){
	return _max(_max(a,b),c);
}

void update(int p,int l,int r,int L,int R,int id){			//插入线段
	if(l>R||r<L)return;
	if(L<=l&&r<=R){
		if(!tp)tp=id;				//如果当前节点没有标记就标记
		int bmid=cmp(ss[tp](mid),ss[id](mid));
		if(bmid==-1||(bmid==0&&tp>id))swap(tp,id);		//在当前区间最优?不变:交换 方便后续更新
		int br=cmp(ss[tp](r),ss[id](r)),bl=cmp(ss[tp](l),ss[id](l));
		if(br==-1||(br==0&&tp>id))update(pr,mid+1,r,L,R,id);		//在右区间有交点则更新
		if(bl==-1||(bl==0&&tp>id))update(pl,l,mid,L,R,id);		//在左区间有交点则更新
		return;
	}
	if(L<=mid)update(pl,l,mid,L,R,id);
	if(R>mid)update(pr,mid+1,r,L,R,id);
}

void add(int a,int b,int c,int d){
	cnt++;
	if(a==c){
		ss[cnt].k=0,ss[cnt].b=(max(b,d));
		ss[cnt].s=ss[cnt].e=a;
		update(1,1,MOD1,a,a,cnt);
	}else{
		ss[cnt].k=((1.0*b-d)/(1.0*a-c)),ss[cnt].b=(1.0*b-ss[cnt].k*a);
		ss[cnt].s=min(a,c);ss[cnt].e=max(a,c);
		update(1,1,MOD1,min(a,c),max(a,c),cnt);
	}
}

pdi query(int p,int x,int l,int r){		//查询
	if(l>x||r<x)return {0,0};		//无交点则返回
	pdi res;
	if(tp)res={ss[tp](x),tp};
	if(l==r)return res;		//是叶节点则返回当前值
	return ___max(res,query(pl,x,l,mid),query(pr,x,mid+1,r));//递归查询子区间
}

signed main(){
	read(n);
	while(n--){
		int op,a,b,c,d;
		read(op);
		if(op){
			read(a);
			read(b);
			read(c);
			read(d);
			a=(a+lastans-1)%MOD1+1;
			c=(c+lastans-1)%MOD1+1;
			b=(b+lastans-1)%MOD2+1;
			d=(d+lastans-1)%MOD2+1;
			if(a>c){
				swap(a,c);swap(b,d);
			}
			add(a,b,c,d);
		}else{
			read(a);
			a=(a+lastans-1)%MOD1+1;
			write(lastans=query(1,a,1,MOD1).second);
		}
	}
	return 0;
}
```
