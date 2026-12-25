简单莫队题。

你只要想到了莫队，就已经结束了。

首先用树状数组简单地维护 $res_i=\displaystyle\sum_{j=1}^{i}[a_j<a_i]$，枚举两端相同颜色的点 $x,y$，那么一个点对 $[x,y]$ 的贡献就是 $res_y-res_x$。

考虑莫队，分别对两侧加数删数考虑即可，四种情况类似，只对左侧加数分析。

维护 $sum_x$ 表示当前区间内所有颜色为 $x$ 的点 $p$ 的 $res_p$ 的和，$cnt_x$ 表示当前区间内有多少个颜色为 $x$ 的数，$ks$  表示当前区间答案。

设当前左侧加入的数为 $x$ ，颜色为 $a_x$ 。

那么新加入的数 $x$ 和所有在区间内颜色相同的数都会有贡献，又由于新加入的数在所有数左侧。

那么有：$ks \leftarrow ks+sum_{a_x}-cnt_{a_x} \times res_x$，$sum_{a_x} \leftarrow sum_{a_x}+ res_x$，$cnt_{a_x} \leftarrow cnt_{a_x} +1$。

本题就做完了，不卡常。

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
const int N=5e5+3;
ll n,m,ks,B,a[N],ans[N],pos[N],tr[N],res[N],sum[N],cnt[N];
vector<ll>col[N];
struct Query{ll l,r,id;}q[N];
bool Cmp(Query a,Query b)
{
	if(pos[a.l]!=pos[b.l])return a.l<b.l;
	return pos[a.l]&1?a.r<b.r:a.r>b.r;
}
void Add(int x,int y){for(;x<=n;x+=x&-x)tr[x]+=y;}
ll Ask(int x){ll s=0;for(;x;x-=x&-x)s+=tr[x];return s;}
void AddL(int x){ks+=sum[a[x]]-cnt[a[x]]*res[x];cnt[a[x]]++;sum[a[x]]+=res[x];}
void AddR(int x){ks+=cnt[a[x]]*res[x]-sum[a[x]];cnt[a[x]]++;sum[a[x]]+=res[x];}
void DelL(int x){cnt[a[x]]--;sum[a[x]]-=res[x];ks-=sum[a[x]]-cnt[a[x]]*res[x];}
void DelR(int x){cnt[a[x]]--;sum[a[x]]-=res[x];ks-=cnt[a[x]]*res[x]-sum[a[x]];}
int main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;B=sqrt(n);
	for(int i=1;i<=n;i++)cin>>a[i],col[a[i]].push_back(i);
	for(int i=1;i<=m;i++)cin>>q[i].l>>q[i].r,q[i].id=i;
	for(int i=1;i<=n;i++)pos[i]=(i-1)/B+1;
	sort(q+1,q+m+1,Cmp);
	for(int i=1;i<=n;i++)for(int j=col[i].size()-1;j>=0;j--)
	    res[col[i][j]]=Ask(col[i][j]),Add(col[i][j],1);
	for(int i=1,kl=1,kr=0;i<=m;i++)
	{
		while(kl>q[i].l)AddL(--kl);
		while(kr<q[i].r)AddR(++kr);
		while(kl<q[i].l)DelL(kl++);
		while(kr>q[i].r)DelR(kr--);
		ans[q[i].id]=ks;
	}
	for(int i=1;i<=m;i++)cout<<ans[i]<<endl;
}
```
