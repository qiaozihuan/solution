神仙同学写了这道题并表示这是*套路*题，所以我就来写了写。

先不管 $q$ 次询问。

一眼望过去有一个很 naive 的 dp 是：

设 $f(i,j)$ 表示考虑前 $i$ 次抽卡，$\prod m=j$ 的最大 $\sum s$。转移易得。

这样是 $O(nv)$ 的。

然后发现我们不关心 $j$ 的具体值，所以想想怎么压缩一下这一维。数据范围和时限启示我们这一维的大小或许是 $O(\sqrt{v})$ 的。实际上确实如此。很*套路*的，我们仅需要知道 $\lfloor\dfrac{v}{\prod m}\rfloor$ 的值就可以列举合法转移，而 $\lfloor\dfrac{v}{x}\rfloor$ 的值众所周知只有 $2\sqrt v$ 个。

这样就可以对一次询问做到 $O(n \sqrt v)$。

考虑很*套路*的对询问区间分治。对于分治区间 $[L,R]$，如果询问 $[l,r]$ 跨过分治区间的中点 $mid$，我们就可以把这个询问的范围拆成 $[L,mid]$ 的一个后缀和 $(mid,R]$ 的一个前缀。对于每个分治区间，dp 求解 $[L,mid]$ 的每个后缀，和 $(mid,R]$ 的每个前缀，询问的时候再拼起来即可。

有时间复杂度 $T(n)=2T(n/2)+O(n\sqrt v)$，所以 $T(n)=O(n\sqrt v \log n)$（好像还有一个 $q\sqrt v$），看起来很大但不怎么卡常。

代码细节不多，写起来很舒服。

注意 $q$ 的范围是 $2\times 10^5$，我开小了调了两个小时。

```cpp
#include<bits/stdc++.h>
using namespace std;
int num[666],id[100005];
struct card{
	int s,m;
};
struct query{
	int id,l,r;
};
vector<card>a[100005];
int n,v;
//666 is an evil number.
int cnt=0;
int f[100005][666],ans[200005];
void solve(int l,int r,vector<query>qs){
	if(qs.empty())return;
	if(l==r){
		int mx=0;
		for(card c:a[l])if(c.m<=v)mx=max(mx,c.s);
		for(query q:qs)ans[q.id]=mx;
		return;
	}
	vector<query>ql,qr;
	ql.clear();qr.clear();
	int mid=(l+r)/2;
	int fl=0;
	for(query q:qs){
		if(q.r<=mid)ql.push_back(q);//左半区间
		else if(q.l>mid)qr.push_back(q);//右半区间
		else fl=1;
	}
	solve(l,mid,ql);
	solve(mid+1,r,qr);
	if(fl){
      //左右分别 dp
		for(int i=l;i<=r;i++)for(int j=0;j<=cnt+1;j++)f[i][j]=0;
		for(card c:a[mid])f[mid][id[v/c.m]]=max(f[mid][id[v/c.m]],c.s);
		for(int i=mid;i>=l;i--){
			for(int j=2;j<=cnt;j++)f[i][j]=max(f[i][j],f[i][j-1]);
			if(i==l)break;
			for(int j=1;j<=cnt;j++)f[i-1][j]=max(f[i-1][j],f[i][j]);
			for(card c:a[i-1])for(int j=1;j<=cnt;j++)if(num[j]>=c.m)f[i-1][id[num[j]/c.m]]=max(f[i-1][id[num[j]/c.m]],f[i][j]+c.s);
		}
		for(card c:a[mid+1])f[mid+1][id[v/c.m]]=max(f[mid+1][id[v/c.m]],c.s);
		for(int i=mid+1;i<=r;i++){
			for(int j=2;j<=cnt;j++)f[i][j]=max(f[i][j],f[i][j-1]);
			if(i==r)break;
			for(int j=1;j<=cnt;j++)f[i+1][j]=max(f[i+1][j],f[i][j]);
			for(card c:a[i+1])for(int j=1;j<=cnt;j++)if(num[j]>=c.m)f[i+1][id[num[j]/c.m]]=max(f[i+1][id[num[j]/c.m]],f[i][j]+c.s);
		}
		for(query q:qs)if(q.l<=mid && q.r>mid)for(int i=1;i<=cnt;i++)ans[q.id]=max(ans[q.id],f[q.l][i]+f[q.r][cnt-i+1]);//查询
	}
}
int main(){
	scanf("%d%d",&n,&v);
	for(int i=1;i<=v;i++){
		if(i==1 || v/i!=v/(i-1)){
			++cnt;
			num[cnt]=v/i;
			id[v/i]=cnt;
		}
	}
	for(int i=1;i<=n;i++){
		int len;
		scanf("%d",&len);
		a[i].resize(len);
		for(int j=0;j<len;j++)scanf("%d%d",&a[i][j].s,&a[i][j].m);
	}
	vector<query>allqueries;
	int Q;
	scanf("%d",&Q);
	allqueries.resize(Q);
	for(int i=0;i<Q;i++){
		scanf("%d%d",&allqueries[i].l,&allqueries[i].r);
		allqueries[i].id=i;
	}
	solve(1,n,allqueries);
	for(int i=0;i<Q;i++)printf("%d\n",ans[i]);
	return 0;
}
```
