太深刻了。

朴素暴力没有前途，哪里能优化？

结构是随机的，只能考虑每次修改操作。

观察到，对于 $(fa_x , x)$ 这条边，会被操作 $(u,v,w)$ 更新当且仅当 $x$ 恰好是 $u,v$ 中一个的祖先。

朴素的想法就是我们求一下这个就做完了。

但是我们并不能直接来求，因为并不独立，考虑容斥。

$f_{i,j}$ 表示 $j$ 是 $i$ 祖先的概率。

那么这条边的贡献就是 $w \times ((f_{u,x}+f_{v,x})-2P(x))$，$P(x)$ 表示 $x$ 同时是 $u$ 和 $v$ 的祖先的概率。

我们用 $h_i$ 表示 $i$ 作为 $\texttt{lca}(u,v)$ 的概率，此时 $P(x)=\sum h_i\times f_{i,x}$。

问题来到如何求 $h_i$。

我们有这么个式子：

$f_{u,x} \times f_{v,x}=g(x)=\sum h_i \times f^2_{i,x}$。

比较好理解，就是假设两者独立然后有算重的地方。

这个时候注意到我们特殊的建边方式，祖先的编号一定小于后代。所以我们倒着处理。此时所有 $k>x$ 的都被处理掉了，只剩下了一个 $h_x=g(x)$。然后再用 $g(x)$ 更新所有 $k<x$ 的 $g(k)$。

然后这样我们只处理了一个操作，但是因为总共有 $m$ 次操作，现在考虑上面那个式子，可以分成前后两个部分，对于第一个部分，直接合并起来就好，考虑第二部分的 $2P(x)w$，如果每个单独做会很麻烦，但是可以直接合并起来一起做，这样的话就是刚才类似的做法就做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
int n,m;
int l[5005];
int r[5005];
int inv[5005];
int f[5005][5005];
int pre[5005][5005];
int g[5005];
int s[5005];
int h[5005];
int ans[5005];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	inv[1]=1;
	for (int i=2;i<=n;i++){
		cin>>l[i]>>r[i];
		inv[i]=(mod-mod/i)*inv[mod%i]%mod;
	}	
	for (int i=1;i<=n;i++){
		if (i>=2){
			int len=r[i]-l[i]+1;
			for (int j=1;j<i;j++){
				int sum=(pre[r[i]][j]-pre[l[i]-1][j]+mod)%mod;
				f[i][j]=sum*inv[len]%mod;
			}
		}
        f[i][i]=1;
        for (int j=1;j<=n;j++){
            pre[i][j]=(pre[i-1][j]+f[i][j])%mod;
		}
	}
		
	cin>>m;
	for (int i=1;i<=m;i++){
		int x,y,w;
		cin>>x>>y>>w;
		for (int j=1;j<=n;j++){
            g[j]=(g[j]+(f[x][j]*f[y][j])%mod*w%mod)%mod;
        }

        for (int j=2;j<=n;j++){
            s[j]=(s[j]+(f[x][j]+f[y][j])%mod*w%mod)%mod;
        }
	}	
    for (int i=n;i>=1;i--){
        h[i]=g[i];
        for (int j=1;j<i;j++){
            g[j]=(g[j]-h[i]*f[i][j]%mod*f[i][j]%mod+mod)%mod;
        }
    }

    for (int i=2;i<=n;i++){
    	int sum=0;

        for (int j=1;j<=n;j++){
            sum=(sum+h[j]*f[j][i]%mod)%mod;
        }
        ans[i]=(s[i]-2*sum%mod+mod)%mod;
    }
	for (int i=2;i<=n;i++){
		cout<<ans[i]<<' ';
	}
	return 0;
}
```
