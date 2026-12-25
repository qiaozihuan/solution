所以说吧，学物理真的很有用。

我们考虑整体法。离线询问，把每个询问归到两个棋子之间，两个棋子间的所有询问称为一个段。我们考虑对整个段进行跳跃操作，具体的，对于一个点的坐标 $x \rightarrow 2 \times a_i - x$，$i$ 是满足在 $a_i  \le x$ 的最大的 $i$。

很难不发现对于一个段的坐标修改可以被抽象为二元组 $(add,f)$ 表示这个段内的新坐标为 $add+f \times x$ 的形式，我们可以同过打 tag 的形式简单处理。考虑限制条件，即 $a_{i-1} < 2 \times a_i-x$，对于一个二元组而言是 $ a_{i-1} < add+f \times x$ 变形可以得到一个关于 $x$ 的不等式，符号方向由 $f$ 正负决定。换句话说，一个段中的所有询问，会以某一个点分成两部分，一部分可以继续跳，一部分不行，对于不能继续跳的部分，就从段中取出，并计算答案。

这里用 set 实现对段的维护，每次不能跳的询问一定是 set 中的前缀或后缀。而新遍历到一个段时，暴力一个一个把这一段中的询问加入 set，并在这些询问上记录时间戳，这样当某个询问被踢出时，踢出的时间减记录的时间戳就是跳的次数。

感觉挺好写的，没啥细节。代码中因为 $f$ 取值为 $-1$ 或 $1$，所以除号统一写成了乘号。

::::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define maxn 3000005
#define ll long long
#define frp freopen
#define fio(in,out) frp(in,"r",stdin),frp(out,"w",stdout)
inline void bug(){cout<<endl;}
template<typename TS,typename ... T>
inline void bug(TS p,T ... x){cout<<p<<" ";bug(x...);}
template<class T=int>
inline T read()
{
	T res=0,f=1;char c;
	for(;(c=getchar())<'0' || c>'9';c=='-'?f=-f:0);
	while(c>='0' && c<='9')res=(res<<3)+(res<<1)+(c^48),c=getchar();
	return res*f;
}
int n,m; 
ll a[maxn],add,f=1,sum,ans[maxn];
struct dat{
	ll x;int i;
	bool operator<(const dat &b)const{
		return x<b.x;
	}
}q[maxn];
set<pair<ll,int>>s;
typedef set<pair<ll,int> >::iterator ite;
int main()
{
	int i,j;
	n=read(),m=read();
	for(i=1;i<=n;++i)a[i]=read<ll>();
	for(i=1;i<=m;++i)q[i].x=read<ll>(),q[i].i=i;
	sort(q+1,q+m+1);a[0]=-2e18,a[n+1]=2e18;
	for(i=n,j=m;i;--i)
	{
		while(j&&q[j].x>a[i])s.insert({(q[j].x-add)*f,q[j].i}),ans[q[j].i]-=sum,--j;
		while(j&&q[j].x==a[i])ans[q[j].i]=0,--j;
		if(2*a[i]-a[i-1]<a[i+1]){
			ll nw=2*a[i]-a[i-1]-add;nw*=f;ite it;
			if(f>0){//nw<=
				auto p=s.lower_bound({nw,0});
				for(;p!=s.end();it=p,++p,s.erase(it))ans[p->second]+=sum;
			}
			else{//nw>=
				auto p=s.upper_bound({nw,10000000});
				if(p!=s.begin()){
					--p;
					for(;p!=s.begin();it=p,--p,s.erase(it))ans[p->second]+=sum;
					ans[p->second]+=sum,s.erase(p);
				}
			}	
		}
		++sum,add=2*a[i]-add,f*=-1;
	}
	for(auto it=s.begin();it!=s.end();++it)ans[it->second]+=sum;//bug("!",it->second,sum);
	for(i=1;i<=m;++i)printf("%lld\n",ans[i]);
	return 0;
}

```
::::
