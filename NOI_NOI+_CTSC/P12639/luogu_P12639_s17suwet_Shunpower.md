这其实就是 [P4099 [HEOI2013] SAO](https://www.luogu.com.cn/problem/P4099)。提供这个题简单的做法。

自然地，设 $f_{i,j}$ 表示 $i$ 子树内填满，根节点排名为 $j$ 的方案数。

考虑树形背包时合并，我们把一个儿子 $v$ 合并到 $u$ 为根的子树内。

不妨设当前 $u$ 排名为 $j$，$v$ 排名为 $k$，新的 $u$ 排名为 $i$。符号不妨设为 $<$（另一侧是对称的），考虑条件：

- $u$ 前面需要有 $i-j$ 个从 $v$ 子树内插进来的数。由于 $v$ 要在 $u$ 后面，所以要满足 $i-j<k$。

考虑系数：

- 刚刚那些数的插入方法数显然等价于把 $i-j$ 个球放入 $j$ 个可空的盒子里，方案数是 ${i-1\choose j-1}$。
- 然后考虑 $i$ 后面的部分。这部分还有 $siz_u-j+1$ 个空位，需要插入剩下的 $siz_v-(i-j)$ 个数，于是方案数是 ${siz_u+siz_v-i\choose siz_u-j}$。

于是我们可以写出 $<$ 这一部分的转移式了：

$$
\sum\limits_{j=1}^{siz_u}\sum\limits_{k=i-j+1}^{siz_v} f_{u,i}\gets f_{u,j}f_{v,k}{i-1\choose j-1}{siz_u+siz_v-i\choose siz_u-j}
$$

注意到整个系数和 $k$ 无关，所以把 $k$ 的部分独立出去做前缀和优化，记为数组 $s_y$，我们有：

$$
\sum\limits_{j=1}^{siz_u} f_{u,i}\gets f_{u,j}(s_{y,siz_y}-s_{y,i-j}){i-1\choose j-1}{siz_u+siz_v-i\choose siz_u-j}
$$

最后考虑 $i$ 的界。注意到 $i$ 至少要继承 $j$ 前面的数，所以 $i\ge j$，但是最多也只会插入 $siz_v$ 个数在前面，所以 $i\le j+siz_v$。

两层循环分别是 $siz_u,siz_v$，直接使用树形背包的复杂度证明，复杂度为 $\mathcal O(n^2)$。

代码写得略乱。

```cpp
int n;
int type[N];
vector <int> p[N];
int dp[N][N],sum[N][N];
int tmp[N];
int siz[N];
const int mod=1e9+7;
void add(int &x,int y){
    x+=y;
    if(x>=mod) x-=mod;
}
ll qpow(ll b,int p){
    if(!p) return 1;
    ll d=qpow(b,p>>1);
    if(p&1) return d*d%mod*b%mod;
    else return d*d%mod;
}
int fac[N],ifac[N];
int C(int n,int m){
    if(n<0||m<0||n<m) return 0;
    return 1ll*fac[n]*ifac[m]%mod*ifac[n-m]%mod;
}
mt19937 rnd(time(0));
void dfs(int x){
    dp[x][1]=1;
    siz[x]=1;
    shuffle(p[x].begin(),p[x].end(),rnd);
    for(auto y:p[x]){
        dfs(y);
        fr1(i,1,siz[x]+siz[y]) tmp[i]=0;
        fr1(j,0,siz[x]){
            fr1(i,j,j+siz[y]){
                int d=i-j;
                if(type[y]) add(tmp[i],1ll*dp[x][i-d]*sum[y][d]%mod*C(i-1,d)%mod*C(siz[x]+siz[y]-i,siz[x]-j)%mod);
                else add(tmp[i],1ll*dp[x][i-d]*(sum[y][siz[y]]+mod-sum[y][d])%mod*C(i-1,d)%mod*C(siz[x]+siz[y]-i,siz[y]-d)%mod);
            }
        }
        siz[x]+=siz[y];
        fr1(i,1,siz[x]){
            dp[x][i]=tmp[i];
        }
    }
    fr1(i,1,siz[x]){
        sum[x][i]=sum[x][i-1];
        add(sum[x][i],dp[x][i]);
    }
}
int main(){
#ifdef Ltp
    freopen("hack.txt","r",stdin);
    freopen("out.txt","w",stdout);
#endif
    ios::sync_with_stdio(false);
    cin>>n;
    fr1(i,2,n){
        int f;
        char c;
        cin>>f>>c;
        type[i]=(c=='>');
        p[f].pb(i);
    }
    fac[0]=1;
    fr1(i,1,n) fac[i]=1ll*fac[i-1]*i%mod;
    ifac[n]=qpow(fac[n],mod-2);
    fr2(i,n-1,0) ifac[i]=1ll*ifac[i+1]*(i+1)%mod;
    dfs(1);
    int ans=0;
    fr1(i,1,n) add(ans,dp[1][i]);
    cout<<ans<<'\n';
    ET;
}
//ALL FOR Zhang Junhao.
```
