考虑哈希，给每个位置赋值一个权值 $v_i$，使得同色 $\oplus$ 为 $0$。我们发现如果将项链断成两半，那么两边 $\oplus$ 均为 $0$。也就是说我们要找区间 $\oplus$ 为 $0$ 的区间个数。用 map 维护前缀 $\oplus$ 等于某个值 $p$ 的前缀个数即可。

考虑将所有前缀 $\oplus$ 等于某个值 $p$ 的前缀塞到一个桶中。找到其中距离 $\frac{n}{2}$ 最近的点对即为切成的两段长度之差绝对值的最小值的切法。可以用双指针做。

总复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define int unsigned long long
#define min(i,j) ((i<j)?i:j)
#define mid ((l+r)>>1)
using namespace std;
mt19937_64 rng(time(0));
int a[1000005],val[1000005],num[1000005],cnt,b[1000005],c[1000005];
vector<int> vc[1000005];
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
	int n,k; cin>>n>>k;
	for(int i=1;i<=n;i++) cin>>a[i],vc[a[i]].push_back(i);
	for(int i=1;i<=k;i++){
		if(vc[i].size()){
			int tot=0;
			for(int j=0;j+1<vc[i].size();j++){
				val[vc[i][j]]=rng();
				tot^=val[vc[i][j]];
			}
			val[vc[i][vc[i].size()-1]]=tot;
		}
	}
	for(int i=1;i<=k;i++) vc[i].clear();
	int ans=0,tmp=0;
	for(int i=1;i<=n;i++){
		tmp^=val[i];
		b[i]=c[i]=tmp;
	}
	sort(c+1,c+n+1);
	cnt=unique(c+1,c+n+1)-c-1;
	for(int i=1;i<=n;i++){
		b[i]=lower_bound(c+1,c+cnt+1,b[i])-c;
		vc[b[i]].push_back(i);
		ans+=num[b[i]];
		num[b[i]]++;
	}
	cout<<ans<<" ";
	int maxv=0;
	for(int i=1;i<=cnt;i++){
		int it=0;
		for(int j=1;j<vc[i].size();j++){
			while(min(vc[i][j]-vc[i][it],n-(vc[i][j]-vc[i][it]))<min(vc[i][j]-vc[i][it+1],n-(vc[i][j]-vc[i][it+1]))) it++;
			maxv=max(maxv,min(vc[i][j]-vc[i][it],n-(vc[i][j]-vc[i][it])));
		}
	}
	cout<<(n-maxv)-maxv;
	return 0;
}
```
