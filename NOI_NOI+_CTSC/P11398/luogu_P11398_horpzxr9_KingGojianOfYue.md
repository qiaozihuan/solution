lxl 留的，写了。这种题还是太少见了。

答案之和不超过 $10^7$，八成可以枚举答案。~~观察标签~~不难注意到可以将原序列分成 $\sqrt{n}$ 个块，第 $i$ 个块维护前 $i$ 个块的众数。修改直接修，查询的话每次遍历块就可以轻松做到 $O((n+m)\sqrt{n}+\sum k)$，然后就可以轻松 MLE+TLE。

有一个类似于 vector 支持随机访问、动态内存的 trick：vector 有一个初始容量 $C$，达到 $C$ 后 $C$ 就会扩充到原来的两倍（倍增的思想），然后将之前的元素存入新开的内存中，再把原先的元素删掉。这个总的时空复杂度均为 $O(n)$ 的。

我们可以利用这种思想做一下：现对于序列维护长度分别为 $2^0,2^1,2^2,...$ 的块（有 $O(\log n)$ 个），然后就跟原分块做法一样。注意到每次复杂度为 $O(\log n+2^{\lceil\log_2 k\rceil})=O(\log n+k)$，轻松跑过。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=3e5+5;
long long a[N],c[N];
int T,n,m,b[N],vl;
struct num{
	long long cnt;int x;
	friend inline bool operator<(const num x,const num y){return x.cnt==y.cnt?x.x<y.x:x.cnt<y.cnt;}
};
struct node{int l,r;vector<long long>cnt;num maxn;};
vector<node>v;
signed main(){
	ios::sync_with_stdio(false);cin.tie(0),cout.tie(0);
	cin>>T>>n>>m;
	v.emplace_back((node){0,0,vector<long long>(n+1,0),{0,0}});
	for(int l=n,r=n,len=1;r;len<<=1,r=l-1,l=max(r-len+1,1))
	v.emplace_back((node){l,r,vector<long long>(n+1,0),{0,0}});vl=v.size()-1;
	v.emplace_back((node){0,0,vector<long long>(n+1,0),{0,0}});
	for(int i=1;i<=n;++i)cin>>a[i]>>b[i];
	for(int i=vl,l,r;i>=1;--i){
		v[i].cnt=v[i+1].cnt,v[i].maxn=v[i+1].maxn,l=v[i].l,r=v[i].r;
		for(int j=l;j<=r;++j)v[i].cnt[b[j]]+=a[j],v[i].maxn=max(v[i].maxn,{v[i].cnt[b[j]],b[j]});
	}
	int op,x,y,q;
	while(m--){
		cin>>op;
		if(op==1){
			cin>>x>>y;a[x]+=y;
			for(int i=1;i<=vl;++i)if(x<=v[i].r)
			v[i].cnt[b[x]]+=y,v[i].maxn=max(v[i].maxn,{v[i].cnt[b[x]],b[x]});
		}else{
			cin>>q;int ans=-1;
			for(int i=1,l,r;i<=vl;++i){
				num now=v[i+1].maxn;l=v[i].l,r=v[i].r;
//				cout<<l<<' '<<r<<":";
//				for(auto it:v[i+1].cnt)cout<<it<<' ';cout<<'\n';
				for(int j=l;j<=r;++j)v[i+1].cnt[b[j]]+=a[j],
				now=max(now,{v[i+1].cnt[b[j]],b[j]}),
//				cout<<now.cnt<<':'<<now.x<<'\n',
				c[j]=now.x*a[j];
				for(int j=r;j>=l;--j)v[i+1].cnt[b[j]]-=a[j],q^=c[j],ans=(ans==-1&&q==0)?j:ans;
				if(ans!=-1){cout<<n-ans+1<<'\n';break;}
			}
		}
	}
	return 0;
}
```
