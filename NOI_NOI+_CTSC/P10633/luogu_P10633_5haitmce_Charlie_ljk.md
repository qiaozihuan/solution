# 前置知识

- 对于 $a(x_1,y_1),b(x_2,y_2)$，$a,b$ 两点的哈夫曼距离为 $|x_1-x_2|+|y_1-y_2|$。
- 对于 $a(x_1,y_1),b(x_2,y_2)$，$a,b$ 两点的切比雪夫距离为 $\max(|x_1-x_2|,|y_1-y_2|)$。

对于此题求的就是哈夫曼距离，如果可以将其转化为切比雪夫距离，问题就好解决的多，实际上这两者的确可以相互转换。

$$\begin{aligned}
|x_1-x_2|+|y_1-y_2|
&=\max(x_1-x_2+y_1-y_2,x_1-x_2-y_1+y_2,-x_1+x_2+y_1-y_2,-x_1+x_2-y_1+y_2)\\
&=\max(|(x_1+y_1)-(x_2+y_2)|,|(x_1-y_1)-(x_2-y_2)|)
\end{aligned}
$$

于是 $(x_1,y_1),(x_2,y_2)$ 两点的哈夫曼距离，转化为了 $(x_1+y_1,x_1-y_1),(x_2+y_2,x_2-y_2)$ 两点的切比雪夫距离。

- 更详细直观的证明详见 [oi-wiki](https://oi-wiki.org/geometry/distance/#%E6%9B%BC%E5%93%88%E9%A1%BF%E8%B7%9D%E7%A6%BB%E4%B8%8E%E5%88%87%E6%AF%94%E9%9B%AA%E5%A4%AB%E8%B7%9D%E7%A6%BB%E7%9A%84%E7%9B%B8%E4%BA%92%E8%BD%AC%E5%8C%96)。

# 解决问题

把每个 $(x,y)$ 都替换为 $(x+y,x-y)$，那么对于每次询问，即询问以 $(x+y,x-y)$ 为中心的，$(x+y-k,x-y-k)$ 为左上角，$(x+y+k,x-y+k)$ 为右下角的矩形中的点的个数。

于是转化为一个三维偏序问题，加上时间戳就是第三维，可以用 cdq 分治解决。

**注意：题目要求不删除历史版本贡献。**

- 温馨提示，cdq 过程中排序使用归并排序可以大幅度减小常数，目前是最优解。

```cpp
#include<bits/stdc++.h>
#define ll long long 
#define endl '\n'
#define sort stable_sort
using namespace std;
const int N=6e4+10,M=3e5+10;
template<typename Tp> inline void read(Tp&x)
{
	x=0;register bool z=true;
	register char c=getchar();
	for(;c<'0'||c>'9';c=getchar()) if(c=='-') z=0;
	for(;'0'<=c&&c<='9';c=getchar()) x=(x<<1)+(x<<3)+(c^48);
	x=(z?x:~x+1);
}
template<typename T,typename ...Tp> inline void read(T &x,Tp &...y){read(x);read(y...);}
template<typename Tp> inline void wt(Tp x)
{if(x>9)wt(x/10);putchar((x%10)+'0');}
template<typename Tp> inline void write(Tp x)
{if(x<0)putchar('-'),x=~x+1;wt(x);}
template<typename T,typename ...Tp> inline void write(T x,Tp ...y){write(x);putchar(' ');write(y...);}
int n,m,cnt,maxx,a[N],ans[N],b[M],c[M];
vector<int>pos;
struct aa {int id,x,y,val;}e[M],tmp[M];
int lowbit(int x) {return x&-x;}
void add(int x,int d) {for(;x<=maxx;x+=lowbit(x)) c[x]+=d;}
int ask(int x)
{
	int ans=0;
	for(;x;x-=lowbit(x)) ans+=c[x];
	return ans;
}
void cdq(int l,int r)
{
	if(l==r) return ;
	int mid=(l+r)>>1,x=l,y=mid+1,tot=l;
	cdq(l,mid),cdq(mid+1,r);
	for(;y<=r;y++)
	{
		for(;e[x].x<=e[y].x&&x<=mid;x++)
		{
			if(e[x].val==0) add(e[x].y,1);
			tmp[tot++]=e[x];
		}
		if(e[y].val!=0) ans[e[y].id]+=e[y].val*ask(e[y].y);
		tmp[tot++]=e[y];
	}
	for(int i=l;i<=x-1;i++) if(e[i].val==0) add(e[i].y,-1);
	for(;x<=mid;x++) tmp[tot++]=e[x];
	for(int i=l;i<=r;i++) e[i]=tmp[i];
}
signed main()
{
	read(n,m);
	for(int i=1;i<=n;i++)
	{
		read(a[i]);
		e[++cnt]={0,i+a[i],i-a[i],0};
	}
	string op;
	for(int i=1,x,y,k;i<=m;i++)
	{
		cin>>op; read(x,k);
		if(op=="Modify") 
		{
			a[x]=k;
			e[++cnt]={i,x+k,x-k,0}; b[cnt]=x-k;
		}
		else
		{
			y=x-a[x],x=x+a[x];
			e[++cnt]={i,x+k,y+k,1}; b[cnt]=y+k;
			e[++cnt]={i,x-k-1,y+k,-1}; b[cnt]=y+k;
			e[++cnt]={i,x+k,y-k-1,-1}; b[cnt]=y-k-1;
			e[++cnt]={i,x-k-1,y-k-1,1}; b[cnt]=y-k-1;
			pos.push_back(i);
		}
	}
	sort(b+1,b+1+cnt);
	b[0]=unique(b+1,b+1+cnt)-(b+1);
	for(int i=1;i<=cnt;i++)
	{
		e[i].y=lower_bound(b+1,b+1+b[0],e[i].y)-b;
		maxx=max(maxx,e[i].y);
	}
	cdq(1,cnt);
	for(int i:pos) write(ans[i]),puts("");
}
```
