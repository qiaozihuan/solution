### 思路

转化太困难了，我只会直接做。

首先，如果只有 $001$ 和 $100$ 的话，你的连通块只有 $1$ 个，所以问题出在 $010$ 上。

不难发现，如果你这一列放了一个 $010$，不管你下一列怎么放，下一列放完之后总是会封存掉一个连通块，所以你可以近似认为一直只存在一个连通块（忽略掉已被封存掉的连通块的话）。

于是有一个 dp，$f_{i,j,k,0/1/2}$ 表示已经放了 $i$ 列，当前这个连通块的大小为 $j$，目前出现过的所有连通块的最大的一个的大小为 $k$，上一列的 $1$ 放在了第 $0/1/2$ 行的方案数。

然后转移的时候钦定下一列放的不是 $010$，这样你就可以保证一直只需要关心一个连通块的大小。然后对于 $010$ 的转移，你直接从 $i$ 转移到 $i+2$ 即可。

转移的时候需要特判一些当前是不是第 $0$ 列，当前列是不是第 $n-1$ 列是否存在的情况。这样做是 $O(n^3)$ 的，但是常数比较大，需要使用 C++98 提交才能通过。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ll unsigned __int128
#define N 305
#define mod 998244353
#define mod2 998244853
#define B1 131
#define B2 13331
#define pii pair<int,int>
#define x first
#define y second
#define pct __builtin_popcount
#define mpi make_pair
#define inf 2e18
#define eps 1e-10
using namespace std;
int id,Tc=1,n,f[3][N<<1][N<<1][3];
string s[3];
bool check(int i,int p){
    if(i==n+1)return 1;
    if(p==0)return s[0][i]!='0'&&s[1][i]!='1'&&s[2][i]!='1';
    if(p==1)return s[0][i]!='1'&&s[1][i]!='0'&&s[2][i]!='1';
    if(p==2)return s[0][i]!='1'&&s[1][i]!='1'&&s[2][i]!='0';
    return 0;
}
void solve(int cs){
	if(!cs)return;
    cin>>n;
    for(int i=0;i<3;i++){
        cin>>s[i];
        s[i]='1'+s[i];
    }
    for(int i=1;i<=n;i++){
        int c0=0,c1=0;
        for(int j=0;j<2;j++){
            c0+=(s[j][i]=='0');
            c1+=(s[j][i]=='1');
        }
        if(c0>2||c1>1){
            cout<<"0\n";
            return;
        }
    }
    memset(f,0,sizeof f);
    f[0][0][0][0]=1;
    for(int i=0;i<n;i++){
        memset(f[(i+2)%3],0,sizeof f[(i+2)%3]);
        for(int j=0;j<=n+n;j++){
            for(int k=j;k<=n+n;k++){
                for(int p=0;p<3;p++){
                    int v=f[i%3][j][k][p];
                    if(!v||p==1)continue;
                    int q=(p==0?2:0);
                    if(check(i+1,q))(f[(i+1)%3][j+2][max(j+2,k)][q]+=v)%=mod;
                    q=p;
                    if(check(i+2,q)&&check(i+1,1))(f[(i+2)%3][j+3-(i==n-1)*2][max(j+3-(i==n-1)*2,k)][q]+=v)%=mod;
                    if(!i&&check(i+1,q))(f[(i+1)%3][j+2][max(j+2,k)][q]+=v)%=mod;
                    q=(p==0?2:0);
                    if(i!=n-1&&check(i+2,q)&&check(i+1,1))(f[(i+2)%3][3-(i==n-1)*2][max(max((int)3-(i==n-1)*2,j+1),k)][q]+=v)%=mod;
                }
            }
        }
    }
    int res=0;
    for(int j=0;j<=n+n;j++){
        for(int k=j;k<=n+n;k++){
            for(int p=0;p<3;p++){
                // if(f[n%3][j][k][p])cerr<<"n "<<j<<' '<<k<<' '<<p<<' '<<f[n%3][j][k][p]<<'\n';
                // if(f[(n+1)%3][j][k][p])cerr<<"n+1 "<<j<<' '<<k<<' '<<p<<' '<<f[(n+1)%3][j][k][p]<<'\n';
                (res+=1ll*f[n%3][j][k][p]*k%mod)%=mod;
                (res+=1ll*f[(n+1)%3][j][k][p]*k%mod)%=mod;
            }
        }
    }
    cout<<res<<'\n';
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	init();
	cin>>id>>Tc;
	for(int cs=1;cs<=Tc;cs++){
		solve(cs);
	}
//	cerr<<clock()*1.0/CLOCKS_PER_SEC<<'\n';
	return 0;
}
```
