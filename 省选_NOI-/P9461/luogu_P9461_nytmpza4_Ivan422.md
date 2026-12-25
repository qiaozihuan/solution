我们发现 $1$ 的出现肯定是最多的，所以我们要考虑 $k\ge 2$ 的贡献。为了不让 $<k$ 的数抢走贡献，我们需要让 $k$ 自己作为区间开头才可以产生贡献。

我们考虑从大到小更新贡献，再对每一个小段单独计算能造成的贡献次数 $cnt$。根据区间的贡献可以计算出实际的贡献是 $k(\sum_{i=1}^n cnt_i(a_i-k+1))=k(\sum_{i=1}^n cnt_ia_i-k(\sum_{i=1}^ncnt_i)+\sum_{i=1}^ncnt_i)$。但是直接计算的时间复杂度过大，无法接受。于是我们考虑先维护 $cnt_i$ 的和记作 $suC$，再维护 $cnt_ia_i$ 的和记作 $suAC$，就可以较为容易得维护出每一个 $k$ 的贡献 $res$。

然后我们需要计算的是 $1$ 所造成的贡献。$2\sim \max a_i$ 的贡献区间数是容易求的，在求 $res$ 的时候就可以同步记录，设为 $cont1$。我们可以事先计算出 $\sum a_i$，然后容易计算出总区间数，即可计算出 $1$ 的贡献。

上面还有一个没有讲解的是**如何维护 $cnt$ 数组**。我们考虑使用 `vector` 记录出每个 $a_i$ 对应的一些 $i$，这些数是有贡献的。每一个 $a_i$ 根据上面的定义都可以贡献到众数 $a_i$。我们考虑使用一个并查集来合并一些段。合并后可以把自己的贡献合并到整个连续段的区间开头，之后就可以同理维护 $suC$ 和 $suAC$ 了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e6+10;
const ll P=998244353;
int n,a[N],cont,fa[N];
ll s[N];
vector<int>endup[N];
int find(int x){
	return(x==fa[x]?x:fa[x]=find(fa[x]));
}
bool beu[N];
ll cnt[N],suAC,suC;
void update(int p){
	beu[p]=1;
	if(beu[p-1])
		fa[find(p-1)]=find(p);
	if(beu[p+1])
		fa[find(p)]=find(p+1);
	cnt[find(p)]+=cnt[p-1]+1;
	(suAC+=(cnt[p-1]+1)*(s[find(p)]-s[p-1])%P)%=P;
	(suC+=(cnt[p-1]+1)*(find(p)-(p-1))%P)%=P;
	return;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>a[i],fa[i]=i;
	for(int i=1;i<=n;i++){
		s[i]=(s[i-1]+a[i])%P;
		endup[a[i]].push_back(i);
		cont=max(cont,a[i]);
	}
	ll res=0,cont1=0;
	for(int i=cont;i>=2;i--){ // the contri. of i
		for(auto ed:endup[i])
			update(ed);
		(res+=(suAC-suC*(i-1)%P)*i%P)%=P;
		(cont1+=(suAC-suC*(i-1)%P)%P)%=P;
	}
	cout<<((res+((s[n]*(s[n]+1)/2)-cont1)%P)%P+P)%P;
	return 0;
}
```
