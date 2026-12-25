这是 $O(2^{n+m}n)$ 的题解，假如被卡掉了请联系撤下。

猜一手结论，我们通过染色能使得所有顶点在被染色的行/列的子矩形都不计入贡献。事实上这是对的，全部染黑即可。

我们不妨先枚举横着染色的状态，那么我们只用考虑剩下没被染色的子矩阵，且只能竖着染。

我们把任意两列满足顶点在这两列上子矩阵个数预处理出来，设其为 $cnt_{i,j}$。然后一个列染色状态的贡献就是所有他能转移到的所有状态的个数和，具体的，$S$ 的贡献为 $\sum_{i,j\in S} cnt_{i,j}$，高维前缀和即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int unsigned long long
#define lowbit(x) (x&-x)

const int N=13;
int n,m,k,c[N][N];
int g[66][66];
int rw[N][N];
int co[N][N];
int cnt[66][1<<12];
int f[5000],h[1<<12];

int exp(int a,int b){
	int ans=1;
	while(b){
		if(b&1) ans=ans*a;
		a=a*a;
		b>>=1;
	}
	return ans;
}

void solve(){
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) cin>>c[i][j];
	int c1=0;
	for(int i=1;i<=n;i++) for(int j=i+1;j<=n;j++) rw[i][j]=c1++;
	int c2=0;
	for(int i=1;i<=m;i++) for(int j=i+1;j<=m;j++) co[i][j]=c2++;
	memset(g,0,sizeof(g));
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			for(int p=1;p<=m;p++){
				for(int q=p+1;q<=m;q++){
					if(c[i][p]==c[j][q]&&c[i][q]==c[j][p]&&c[i][q]!=c[i][p]){
						g[rw[i][j]][co[p][q]]=1;
					}
				}
			}
		}
	}
	memset(cnt,0,sizeof(cnt));
	for(int i=0;i<c1;i++){
		for(int j=0;j<(1<<m);j++){
			if(!j) continue;
			int low=lowbit(j);
			int col1=__builtin_ctz(low)+1;
			cnt[i][j]=cnt[i][j^low];
			int bit=j^low;
			while(bit){
				int col2=__builtin_ctz(bit)+1;
				cnt[i][j]+=g[i][co[min(col1,col2)][max(col1,col2)]];
				bit^=(1<<(col2-1));
			}
		}
	}
	memset(f,0,sizeof(f));
	for(int C=0;C<(1<<m);C++){
		memset(h,0,sizeof(h));
		for(int i=1;i<=n;i++){
			for(int j=i+1;j<=n;j++){
				h[(1<<(i-1))|(1<<(j-1))]+=cnt[rw[i][j]][C];
			}
		}
		for(int i=0;i<n;i++){
			for(int j=0;j<(1<<n);j++){
				if(j&(1<<i)){
					h[j]+=h[j^(1<<i)];
				}
			}
		}
		for(int j=0;j<(1<<n);j++){
			f[h[j]]++;
		}
	}
	int ans=0;
	for(int i=0;i<5000;i++){
		if(f[i]) ans+=exp(f[i],k);
	}
	cout<<ans<<endl;
}

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	int T;cin>>T;while(T--) solve();
	return 0;
}
``
