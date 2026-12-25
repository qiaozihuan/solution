有点高妙。

注意到**在任意时刻，至多有 $1$ 种汉堡被私吞。**（就是被某人拿错了）

于是可以考虑将状态设为这个被私吞的汉堡。

设 $f_j$ 表示被私吞的汉堡是第 $j$ 种的概率。

考虑转移。

假设考虑完前 $i-1$ 个人，现在考虑第 $i$ 个人，若此人不是 $b_i$ 的最后一个，那么此人一定可以拿到自己的汉堡。

反之，此人就有 $f_{b_i}$ 的概率吃不到自己的汉堡，必须要去私吞别人的汉堡。

转移为 $\forall j,f_j = f_j + f_{b_i} \times \dfrac{k_j}{n-i+1}$。其中，$k_j$ 是到目前为止，第 $j$ 种汉堡剩下的个数。

答案就是 $f_{b_1}$，即有人将 $b_1$ 私吞的那个汉堡又私吞了回去，使得后面的人都能够吃上自己的汉堡。

至此可以得到 $O(n+m^2)$ 的做法。

:::info[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
using db=double;
ll const maxm=5e5;
ll const maxn=1e6;
ll n;
ll b[maxn+1];
ll cnt[maxm+1];
db f[maxm+1];
ll ct[maxm+1];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n;
	for(ll i=1;i<=n;i++){
		cin>>b[i];
	}
	for(ll i=1;i<=n;i++){
		cnt[b[i]]++;
	}
	for(ll i=1;i<=m;i++){
		f[i]=(db)cnt[i]/n;
	}
	cout<<fixed<<setprecision(15);
	for(ll i=2;i<n;i++){
		ct[b[i]]++;
		if(ct[b[i]]==cnt[b[i]]){
			db g=f[b[i]]/(n-i+1);
			for(ll j=1;j<=m;j++){
				f[j]+=g*(cnt[j]-ct[j]);
			}
		}
	}
	cout<<f[b[1]];
	
	
	
	return 0;
}
```

:::

然后你又发现，$f$ 的转移可以先打标记，查询时用一个前缀和分段统计贡献可以做到总共 $O(n)$，于是这题就做完了。
