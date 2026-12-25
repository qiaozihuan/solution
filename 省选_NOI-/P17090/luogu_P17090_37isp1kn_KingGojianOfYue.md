规定数列 $x$ 定义为：$x_1=l$，$x_2$ 为从 $x_1$ 开始从左往右第一个大于 $a_{x_1}$ 的数的下标，$x_3$ 为从 $x_2$ 开始从左往右第一个大于 $a_{x_2}$ 的数的下标，以此类推。

手玩一下，发现答案是刨去下标属于 $x$ 的数之后，剩下的数满足 $a_i\ge a_{i+1}$ 的数量（若没有剩下的数则为 $-1$）加上 $2$。

不难考虑以 $l$ 为端点从右到左进行离线扫描线，每次单调栈弹数时把这个数的贡献加到树状数组即可。

部分分除了排列那档都还不错。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
struct{
//省略某个较快插入查询前驱后继的数据结构
}s;
constexpr int N=5e5+5;
int n,m,a[N];
struct{
//省略某个单点加减查询前缀和的数据结构
}t;
struct query{int l,r,id;}q[N],q2[N];
int ans[N],st[N],top,c[N];
inline void change(int x){
	int pr=s.pre(x),su=s.suf(x);s.ins(x);
	int apr=(pr<0)?(0x3f3f3f3f):a[pr],asu=(su>n)?(0):a[su];
	if(su<=n&&apr>=asu)t.del(su);
	if(apr>=a[x])t.add(x);
	if(su<=n&&a[x]>=asu)t.add(su);
}
#define getchar_unlocked() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
char buf[1<<20],*p1=buf,*p2=buf;
inline int read(){
	int x=0;short f=1;char c=getchar_unlocked();while(c<'0'||c>'9'){if(c=='-')f*=-1;c=getchar_unlocked();}
	while(c>='0'&&c<='9')x=(x<<3)+(x<<1)+(c^48),c=getchar_unlocked();return x*=f;
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	n=read(),m=read();
	for(int i=1;i<=n;++i)a[i]=read();
	for(int i=1;i<=m;++i)q2[i].l=read(),q2[i].r=read(),++c[q2[i].l],q2[i].id=i;
	for(int i=n;i>=1;--i)c[i]+=c[i+1];for(int i=1;i<=m;++i)q[c[q2[i].l]--]=q2[i];
	int idx=1;
	for(int i=n;i>=1;--i){
		while(top&&a[i]>=a[st[top]])change(st[top]),--top;
		st[++top]=i;
		while(idx!=m+1&&q[idx].l==i)ans[q[idx].id]=t.query(q[idx].r)+1,++idx;
	}
	for(int i=1;i<=m;++i)cout<<ans[i]<<'\n';
	return 0;
}
```
