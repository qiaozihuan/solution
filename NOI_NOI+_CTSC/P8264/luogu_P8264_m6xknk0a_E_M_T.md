考虑直接分块，块长为 $B$。每个块维护 $f(v)$ 表示 $v$ 经过这个块内所有数的操作之后会变成什么，不难发现 $f(v)\in [0,V]$，将每个块都存 $V$ 个信息即可。

然后询问的时候就可以 $O(B+\frac{n}{B})$ 直接暴力将散块整块拼起来了。

于是问题就在于如何处理 $f$。

考虑以 $v$ 为 $x$ 坐标，$v$ 操作后变为的数 $f(v)$ 为 $y$ 坐标建系，一开始图像是 $y=x$。

![](https://cdn.luogu.com.cn/upload/image_hosting/5f5vxhwh.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

然后考虑如果有一个 $a_i$ 来操作会对图像造成什么影响。

![](https://cdn.luogu.com.cn/upload/image_hosting/wu9gr6yd.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

绿色的线即操作之后的图像。

注意到 $f(v)'=\vert f(v)-x\vert$ 只和 $f(v)$ 有关，我们发现上图中 $x$ 轴上左右以 $f(v_1)=a_i$ 的 $v_1$ 为中点的点对的 $f(v)$ 是相同的，也就是说它们两点之后无论怎么操作都是一样的。

于是考虑将这两个点合并到一起，然后就可以只处理一个点了。

考虑将长度较短的一段合并到长度较长的一段，否则较长的一段会合并空。对于中点为 $v_1$ 的 $x$ 坐标的点对 $(x_1,x_2)$，显然有 $x_1+x_2=2v_1$，合并时直接找到另一个点即可。

然后我们就可以将要处理的值域缩小一段，这个地方可以直接暴力并查集维护，因为每个点只合并一次所以复杂度是对的。

假设线段的斜率 $k=1$，反过来情况类似。此时 $v_1$ 左边的图像有 $y<a_i$，右边有 $y>a_i$。

* 对于左边合并到右边，$f(v)'=f(v)-x$，打一个全局加的标记即可。
* 对于右边合并到左边，$f(v)'=x-f(v)$，打一个全局取反和加的标记即可。注意取反时要将 $k$ 和 $b$ 都取反。

注意 $v_1$ 不能合并，需要保留。

然后就是如何找到 $y$ 坐标为 $a_i$ 的点的 $x$ 坐标。

不难发现我们在操作过程中实质上只打了一些标记，也就是只维护了一条线段，所以直接根据 $x=\frac{a_i-b}{k}$ 计算。

最后因为减少了值域，所以可能出现 $x$ 在值域左边或者右边的情况，这些情况都只需要打标记即可。

复杂度 $O(\frac{B}{n}V\alpha(V))$，不过有人说这个地方并查集的复杂度是近乎 $O(1)$ 的。

然后时间复杂度就是 $O(\frac{n}{B}V\alpha(V)+q(B+\frac{n}{B}))$。

实际上块长随便取个几百都能过，至少我试了几个都是能过的。

```cpp
#include<bits/stdc++.h>
#define sd std::
// #define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define ff(i,a,b) for(int i=(a);i>=(b);i--)
#define me(x,y) memset(x,y,sizeof x)
#define pii sd pair<int,int>
#define X first
#define Y second
#define dbg(x) sd cout<<#x<<":"<<x<<" "
#define dg(x) sd cout<<#x<<":"<<x<<"\n"
#define inf 1e10
int read(){int w=1,c=0;char ch=getchar();for(;ch>'9'||ch<'0';ch=getchar()) if(ch=='-') w=-1;for(;ch>='0'&&ch<='9';ch=getchar()) c=(c<<3)+(c<<1)+ch-48;return w*c;}
void printt(int x){if(x>9) printt(x/10);putchar(x%10+48);}
void print(int x){if(x<0) putchar('-'),printt(-x);else printt(x);}
void put(int x){print(x);putchar('\n');}
void printk(int x){print(x);putchar(' ');}
const int N=2e5+10,Blen=200,V=1e5;
int n,m,B,size,pos[N],fa[V+10],a[N],L[N],R[N];
int f[Blen][V+10];
int find(int x)
{
	return fa[x]==x?x:fa[x]=find(fa[x]);
}
void merge(int x,int y)//将x合并到y上
{
	x=find(x),y=find(y);
	if(x!=y) fa[x]=y;//
}
void solve()
{
	n=read();m=read();
	B=600;
	F(i,1,n) a[i]=read();
	size=n/B+(n%B!=0);
	F(i,1,size)
	{
		L[i]=R[i-1]+1;
		R[i]=sd min(i*B,n);
		F(j,L[i],R[i]) pos[j]=i;
	}
	F(i,1,size)
	{
		F(v,0,V) fa[v]=v;
		int l=0,r=V,k=1,b=0;
		F(j,L[i],R[i])
		{
			int ma=sd max(l*k+b,r*k+b),mi=sd min(l*k+b,r*k+b);
			if(a[j]>ma) k*=-1,b*=-1,b+=a[j];
			else if(a[j]<mi) b-=a[j];
			else
			{
				int x=(a[j]-b)/k;
				int len1=x-l,len2=r-x;
				if(len1<len2)//把左边合并到右边
				{
					F(p,l,x-1) merge(p,2*x-p);
					if(k==-1) k*=-1,b*=-1,b+=a[j];
					else b-=a[j];
					l=x;
				}
				else
				{
					F(p,x+1,r) merge(p,2*x-p);
					if(k==-1) b-=a[j];
					else k*=-1,b*=-1,b+=a[j];
					r=x;
				}
			}
		}
		
		F(v,0,V) f[i][v]=find(v)*k+b;
	}
	int last=0;
	while(m--)
	{
		int l=read()^last,r=read()^last,v=read()^last;
		if(pos[l]==pos[r])
		{
			F(i,l,r) v=abs(v-a[i]);
		}
		else
		{
			F(i,l,R[pos[l]]) v=abs(v-a[i]);
			F(i,pos[l]+1,pos[r]-1) v=f[i][v];
			F(i,L[pos[r]],r) v=abs(v-a[i]);
		}
		put(last=v);
	}
}
int main()
{
// 	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	int T=1;
	// T=read();
	while(T--) solve();
    return 0;
}
```
