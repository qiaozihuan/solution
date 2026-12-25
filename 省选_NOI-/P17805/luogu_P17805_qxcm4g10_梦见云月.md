通过此题顺利让我们倒数第二次超过了 rk1。

$n$ 这么小，考虑状压大炮。

注意到对于一个 $L_i$，在处理完他之后，$R_{1\sim i}$ 都必须被处理好，因为按照规则，后续的 $L$ 都无法处理 $1\sim i$ 的这些 $R$。

那我们定义 dp 状态形如 $f_{i,S}$ 表示处理完了第 $i$ 个元素，$L$ 的 $1\sim i$ 与 $R$ 的 $i+1\sim n$ 的处理情况是 $S$。

前半部分是 $L$ 的选择情况，后半部分是 $R$ 的被选择情况。

初始化 $f_{0,0}=0$。

答案就是 $\min f_{n,S}$。

我们可以先预处理每个 $L$ 关于他指向的 $R$ 的选择情况，以及贡献，并且标记一下不能共选的情况。

预处理贡献的时候，枚举子集暴力算就好，反正最多是 $3$。

转移的时候考虑 $L_i$ 选或不选，如果不选，那么 $f_{i-1,T}$ 中，$T$ 的第 $i$ 位一定要是 $1$ 不然会非法。

此外还要判断上面预处理出的非法情况。

只要合法，那么就可以按照预处理出的贡献直接转移了。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int inf=1e9;

int f[22][(1<<18)];
char G[20][25];
char A[20][25];
int val[20];
int b[20][4];
int cnt[20]; 
int c[20][8];
int v[20][8];
int num[20];
int bad[20];

int n;
 
inline void solve(){
	cin>>n;
	for (int i=0;i<n;i++){
		cin>>G[i];
	}
	for (int i=0;i<n;i++){
		cin>>A[i];
	}
	for (int i=0;i<n;i++){
		cin>>val[i];
	}
    for (int i=0;i<n;i++){
        cnt[i]=0;
        for (int j=0;j<n;j++){
        	if (G[i][j]=='1'){
            	b[i][cnt[i]++]=j;
			}
		}

        num[i]=0;
        for (int s=1;s<(1<<cnt[i]);s++){
            int cs=0;
			int ct=0;
            for (int j=0;j<cnt[i];j++)
                if (s&(1<<j)){
                    cs|=( 1 << (  b[i][j]-i  ) );
                    ct++;
                }
            int w=1;
            for (int j=0;j<ct;j++){
            	w*=val[i];
			}
            c[i][num[i]]=cs;
            v[i][num[i]]=w;
            num[i]++;
        }

        bad[i]=0;
        for (int j=0;j<i;j++){
            if (A[i][j]=='1'){
            	bad[i]|=(1<<j);
			}
		}
    }
    for (int i=0;i<(1<<n);i++){
    	f[0][i]=inf;
	}
    f[0][0]=0;

    for (int i=0;i<n;i++){
        for (int j=0;j<(1<<n);j++){
        	f[i+1][j]=inf;
		}
        for (int j=0;j<(1<<n);j++){
            if (f[i][j]==inf){
            	continue;
			}

            int sl=j&((1<<i)-1);
            int sr=j>>i;

            if (sr&1){
                int nex= sl | ( (sr>>1) << (i+1) );
            	f[i+1][nex]=min(f[i][j],f[i+1][nex]);
            }

            if ((sl&bad[i])==0){
                for (int o=0;o<num[i];o++){
                    if (!(  (sr|c[i][o])  &1)){
                    	continue;
					}
                    int nex =( sl | (1<<i) )   |   ( ( ( sr|c[i][o] )  >>1  )  << (  i+1  ));
                    f[i+1][nex]=min(f[i+1][nex],f[i][j]+v[i][o]);
                }
            }
        }
    }
    int ans=inf;
    for (int i=0;i<(1<<n);i++){
    	ans=min(ans,f[n][i]);
	}
    if (ans==inf){
    	cout<<"-1\n";
	}
	else{
		cout<<ans<<"\n";
	}
	return;
}

int T;
signed main(){
	cin>>T;
    while (T--){
        solve();
    }
    return 0;
}
```
