## 思路

首先若某天练习的技能的熟练度在未来某天减到 $0$，那么可以看成这天没练，也就是说，我们不用管 chkmax。

使用 $dp_{i,j,k}$ 表示最后一次练第一个技能在第 $i$ 天，练第二个技能在第 $j$ 天，练第三个技能在第 $k$ 天。
然后我们加入 $\max(i,j,k)+1$ 这一天进行转移即可。时间复杂度 $O(n^3)$。

考虑如何进一步优化。设 $f_{i,j,k}$ 表示一个在 $i$，一个在 $j$，一个在 $\max(i,j)+1$，相对顺序关系为 $k(0 \le k<6)$ 的最大熟练度。转移即枚举下一个与 $\max(i,j)+1$ 这天所练技能不同的是哪一天，设为 $nxt$。转移到 $f_{i,nxt-1,k'}$ 和 $f_{nxt-1,j,k''}$ 即可。

进而我们发现转移到的是一行或一列的后缀，而且可以拆为 $kx+b$ 形式，故使用李超线段树优化即可。

同时，我们还可以用本题中其他题解的思路，也就是说只有 $|i-j| \le O(\sqrt V)$ 的 $(i,j)$ 有用，故我们的最终复杂度达到了高贵的 $O(n^2+n \min(n,\sqrt V) \log n)$。

## code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1000;
int n, a[N+5][3], sa[N+5][3];
int dp[N+5][N+5];
int f[N+5][N+5][6];
int calc(int n){return n * (n+1) / 2;}
int calc(int x, int y){
    if(x != 0 && y != 0)return 0;
    if(x != 1 && y != 1)return 1;
    if(x != 2 && y != 2)return 2;
    assert(0);
}
int calcid(int x, int y){
    if(x == 0 && y == 1)return 0;
    if(x == 0 && y == 2)return 1;
    if(x == 1 && y == 0)return 2;
    if(x == 1 && y == 2)return 3;
    if(x == 2 && y == 0)return 4;
    if(x == 2 && y == 1)return 5;
    assert(0);
}
void chkmax(int &x, int y){
    if(x < y)x = y;
}
int calcfr(int k){return k >> 1;}
int calcen(int k){
    if(k == 0)return 2;
    if(k == 1)return 1;
    if(k == 2)return 2;
    if(k == 3)return 0;
    if(k == 4)return 1;
    if(k == 5)return 0;
    assert(0);
}
struct line{
    int k, b;
}H[N+5][6][2050], L[N+5][6][2050];
int get(line &L, int x){
    return L.k*x+L.b;
}
void chg(line *f, int now, int l, int r, line x){
    while(1){
        int mid = (l + r) >> 1;
        if(__builtin_expect(get(x,mid)>get(f[now],mid), 0))swap(x,f[now]);
        if(__builtin_expect(l==r, 0))return;
        if(get(x,l)>get(f[now],l))now *= 2, r = mid;
        else if(get(x,r)>get(f[now],r))now = now*2+1, l = mid + 1;
        else return;
    }
}
int qry(line *f, int now, int l, int r, int x){
    int rt = 1, s = 0;
    while(1){
        s = max(s, get(f[rt], x)); if(l == r || f[rt].b==-1e9) return s;
        int mid = (l + r) >> 1;
        if(x <= mid) rt = rt << 1, r = mid; else rt = rt << 1 | 1, l = mid + 1;
    }
}
void solve(){
    cin >> n;
    for(int i = 1; i <= n; i++){
        cin >> a[i][0] >> a[i][1] >> a[i][2];
        for(int j = 0; j < 3; j++)sa[i][j] = sa[i-1][j]+a[i][j];
    }
    for(int i = 0; i <= n+1; i++){
        for(int j = 0; j <= n+1; j++){
            for(int k = 0; k < 6; k++)f[i][j][k] = -1e9;
        }
    }
    int ans = 0;
    for(int x = 0; x < 3; x++){
        ans = max(ans, sa[n][x]);
        for(int y = 0; y < 3; y++){
            if(x==y)continue;
            for(int i = 0; i <= n+1; i++){
                for(int j = 0; j <= n+1; j++){
                    dp[i][j] = -1e9;
                }
            }
            dp[0][0] = 0;
            for(int i = 0; i <= n; i++){
                for(int j = 0; j <= n; j++){
                    if(dp[i][j] < 0)continue;
                    if(max(i,j)==n){
                        ans = max(ans, dp[i][j]-calc(n-i)-calc(n-j));
                        continue;
                    }
                    chkmax(f[i][j][calcid(x,y)], dp[i][j]);
                    chkmax(dp[max(i,j)+1][j], dp[i][j]-(i==0?0:calc(max(i,j)-i))+a[max(i,j)+1][x]);
                    chkmax(dp[i][max(i,j)+1], dp[i][j]-(j==0?0:calc(max(i,j)-j))+a[max(i,j)+1][y]);
                }
            }
        }
    }
    for(int i = 0; i < 6; i++){
        for(int j = 1; j <= n; j++){
            for(int k = 0; k < 1<<__lg(n)+1; k++){
                H[j][i][k] = line{0,-1000000000};
                L[j][i][k] = line{0,-1000000000};
            }
        }
    }
    for(int i = 1; i < n; i++){
        for(int j = 1; j < n; j++){
            for(int k = 0; k < 6; k++){
                int x = calcfr(k), z = calcen(k);
                int y = calc(x,z);
                if(i<j){
                    int K = calcid(x,z);
                    if(j==i+1){
                        for(int w=1;w<=i;w++){
                            int I = i, J = w;
                            if(abs(I-J)<=200)chg(H[i][k], 1, 1, n, line{J*2+1,f[I][J][K]-(J+1)*J+(J*2+1)});
                        }
                    }else{
                        int I = i, J = j-1;
                        if(abs(I-J)<=200)chg(H[i][k], 1, 1, n, line{J*2+1,f[I][J][K]-(J+1)*J+(J*2+1)});
                    }
                }
                if(i>j){
                    int K = calcid(z,y);
                    if(i==j+1){
                        for(int w=1;w<=j;w++){
                            int I = w, J = j;
                            if(abs(I-J)<=200)chg(L[j][k], 1, 1, n, line{I*2+1,f[I][J][K]-(I+1)*I+(I*2+1)});
                        }
                    }else{
                        int I = i-1, J = j;
                        if(abs(I-J)<=200)chg(L[j][k], 1, 1, n, line{I*2+1,f[I][J][K]-(I+1)*I+(I*2+1)});
                    }
                }
                if(abs(i-j)<=200){
                    chkmax(f[i][j][k],(qry(H[i][k], 1, 1, n, j)-(j+1)*(j+1))/2+sa[j][y]);
                    chkmax(f[i][j][k],(qry(L[j][k], 1, 1, n, i)-(i+1)*(i+1))/2+sa[i][x]);
                    ans = max(ans, -calc(n-i)-calc(n-j)+f[i][j][k]+sa[n][z]-sa[max(i,j)][z]);   
                    f[i][j][k]=f[i][j][k]-sa[max(i,j)][z]<<1;
                }
            }
        }
    }
    cout << ans << '\n';
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int T;
    cin >> T;
    while(T--){
        solve();
    }
    return 0;
}
```
