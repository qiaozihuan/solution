我说这个提前贡献很容易想到吧，为啥题解区没多少这种做法。

注意到 $A$ 的出队顺序是固定的。而 $B$ 在任意时刻，能被加入可重集的只有栈顶往下的一段元素。

所以设出状态 $f_{t,i,j,k}$ 表示进行了 $t$ 次操作，现在队列出了 $i$ 次，$B$ 大小为 $j$，**钦定** $B$ 前 $k$ 个数能造成贡献。对于一个数，我们就可以在入栈时算出贡献。转移可以参考下面的，这样是 $O(n^4)$ 过不了。

注意到我们实际关注的只有 $B$ 中能否将要造成贡献的数全部放到可重集中，所以我们实际上不关注 $B$ 的大小，于是可以去掉刚才 $j$ 一维。

但这样我们不知道当 $j=0$ 时，栈底是否有不能造成贡献的数，所以在上面的状态加入 $0/1$ 一维表示栈底是否有不能造成贡献的数即可。转移见代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int N=205,mod=998244353;
int n,m,a[N];
int f[2][N][N][2],g[2][N][N][2];

void solve(){
	memset(f,0,sizeof f);
	memset(g,0,sizeof g);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	f[0][0][0][1]=1;
	for(int i=1;i<=m;i++){
		int o;cin>>o;
		int cur=(i-1)&1,nxt=i&1;
        memset(f[nxt],0,sizeof f[nxt]);
        memset(g[nxt],0,sizeof g[nxt]);
		for(int i=0;i<=n;i++){
			for(int j=0;j<=i;j++){
				if(!f[cur][i][j][0]&&!f[cur][i][j][1]) continue;
				if(o&1){
					if(i==n){
						(f[nxt][i][j][0]+=f[cur][i][j][0])%=mod;
						(g[nxt][i][j][0]+=g[cur][i][j][0])%=mod;
						(f[nxt][i][j][1]+=f[cur][i][j][1])%=mod;
						(g[nxt][i][j][1]+=g[cur][i][j][1])%=mod;
					}
					else{
						(f[nxt][i+1][j][0]+=f[cur][i][j][0])%=mod;
						(g[nxt][i+1][j][0]+=g[cur][i][j][0]+f[cur][i][j][0]*a[i+1])%=mod;
						(f[nxt][i+1][j][1]+=f[cur][i][j][1])%=mod;
						(g[nxt][i+1][j][1]+=g[cur][i][j][1]+f[cur][i][j][1]*a[i+1])%=mod;
					}
				}
				if(o&2){
					if(i==n){
						(f[nxt][i][j][0]+=f[cur][i][j][0])%=mod;
						(g[nxt][i][j][0]+=g[cur][i][j][0])%=mod;
						(f[nxt][i][j][1]+=f[cur][i][j][1])%=mod;
						(g[nxt][i][j][1]+=g[cur][i][j][1])%=mod;
					}
					else{
						(f[nxt][i+1][j+1][0]+=f[cur][i][j][0])%=mod;
						(g[nxt][i+1][j+1][0]+=g[cur][i][j][0]+f[cur][i][j][0]*a[i+1])%=mod;
						(f[nxt][i+1][j+1][1]+=f[cur][i][j][1])%=mod;
						(g[nxt][i+1][j+1][1]+=g[cur][i][j][1]+f[cur][i][j][1]*a[i+1])%=mod;
						if(!j){
							(f[nxt][i+1][j][0]+=f[cur][i][j][0])%=mod;
							(g[nxt][i+1][j][0]+=g[cur][i][j][0])%=mod;
							(f[nxt][i+1][j][0]+=f[cur][i][j][1])%=mod;
							(g[nxt][i+1][j][0]+=g[cur][i][j][1])%=mod;
						}
					}
				}
				if(o&4){
					if(!j){
						(f[nxt][i][j][1]+=f[cur][i][j][1])%=mod;
						(g[nxt][i][j][1]+=g[cur][i][j][1])%=mod;
					}
					else{
						(f[nxt][i][j-1][1]+=f[cur][i][j][1])%=mod;
						(g[nxt][i][j-1][1]+=g[cur][i][j][1])%=mod;
						(f[nxt][i][j-1][0]+=f[cur][i][j][0])%=mod;
						(g[nxt][i][j-1][0]+=g[cur][i][j][0])%=mod;
					}
				}
			}
		}
	}
	int res=0;
	for(int i=0;i<=n;i++) (res+=g[m&1][i][0][0]+g[m&1][i][0][1])%=mod;
	cout<<res<<endl;
}

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	int T,_;cin>>T>>_;while(T--) solve();
	return 0;
}
```
