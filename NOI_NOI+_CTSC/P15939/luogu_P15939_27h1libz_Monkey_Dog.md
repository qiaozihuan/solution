普通贪心是，因为每口贡献都一样是一次，所以考虑越早选越好，对于每段甜的能吃就吃，剩余的甜的减去后一段的辣的，有剩余就留到下一段甜的去吃。

考虑优化，在有些甜的段结束后，有可能会有一段辣的隔开导致前面的留下的甜的留不到后面一段，也就是 $a_i\ge lst$。这时考虑记录 $p_i$ 表示 $i$ 最小的能持续延伸的段，也就是会导致没办法把 $i$ 继续传下去的那段辣的的前一段。那么也就是 $(s_{p_i}-s_i)\bmod k\le a_i$ 其中 $s_i$ 代表 $1$ 到 $i$ 块中甜团子的数量减去辣团子的数量。

最终方案肯定是每一次的 $i$ 到 $p_i$ 然后 $p_i+1$ 到 $p_{p_i+1}$ 以此类推，因为这样有剩余可定能留给下一口，没剩余又不会导致后一口多吃辣团子。然后倍增，记录 $f_{i,0}=p_i+1$ 以及对应段能够吃几口，倍增从 $l$ 跳到 $r$。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(j) (*j).first
#define S(j) (*j).second
const int N=5e5+5;
int n,Q,k,a[N],l,r,s[N],f[N][25],g[N][25];
signed main(){
	scanf("%ld %ld %ld",&n,&Q,&k);
	for(int i=1;i<=n;i++){
		scanf("%ld",&a[i]);
		s[i]=s[i-1]+((i&1)?a[i]:-a[i]);
		f[i][0]=n+1;
	}
	set<pair<int,int>> q;
	for(int i=1;i<=n;i++){
		int t=(s[i-1]%k+k)%k;
		if(i%2==0){
			auto j=q.upper_bound({t,n+1});
			while(!q.empty()&&j!=q.begin()){
				j--;
				if((t-F(j)+k)%k<a[i]){
					f[S(j)][0]=i;
					j=q.erase(j);
				}else break;
			}
			while(!q.empty()&&(t-F(q.rbegin())+k)%k<=a[i]){
				f[S(q.rbegin())][0]=i;q.erase(*q.rbegin());
			}
			f[i][0]=i+1;
		}else q.insert({t,i});
	}
	for(int i=1;i<=n;i++)g[i][0]=max(0ll,(s[f[i][0]-1]-s[i-1])/k);
	for(int i=1;i<=20;i++)
		for(int j=1;j<=n;j++)f[j][i]=f[f[j][i-1]][i-1],g[j][i]=g[j][i-1]+g[f[j][i-1]][i-1];
	while(Q--){
		scanf("%ld %ld",&l,&r);
		int x=l,as=0;
		for(int i=20;i>=0;i--){
			if(f[x][i]&&f[x][i]<=r){
				as+=g[x][i];x=f[x][i];
			}
		}
		as+=max(0ll,(s[r]-s[x-1])/k);
		printf("%ld\n",as);
	}
}
```
