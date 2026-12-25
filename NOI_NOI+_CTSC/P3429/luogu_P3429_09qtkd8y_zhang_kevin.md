我们认为如果第 $i$ 只区在上游则 $x_i = 1$，否则 $x_i = 0$。

则假设 $i$ 认识的区为 $a_1 \sim a_k$，则分情况讨论：

- $k$ 是奇数：这要求 $x_i$ 与 $\bigoplus\limits_{i = 1}^k x_{a_i}$ 不同，即二者异或起来得 $1$。

- $k$ 是偶数：这要求任意一边都是偶数个，即 $\bigoplus\limits_{i = 1}^k x_{a_i} = 0$。

然后跑高斯消元就行了，注意 bitset 优化，且可能存在自由元，时间复杂度 $\mathcal{O}(\frac{n^3}{\omega})$。

```cpp
namespace Solution{
    int n, a[2005][2005], pos[2005], ans[2005];
    bitset<2005> f[2005];
    inline bool judge(int i){
        int x = 0;
        fo(j, 1, n) x ^= f[i][j] * ans[j];
        return x == f[i][n + 1];
    }
    inline bool check(){
        fo(i, 1, n){
            if(!judge(i)){
                return false;
            }
        }
        return true;
    }
    inline void Solve(){
        rd(n);
        fo(i, 1, n){
            rd(a[i][0]);
            fo(j, 1, a[i][0]) rd(a[i][j]);
            if(a[i][0] & 1){
                f[i].set(i);
                fo(j, 1, a[i][0]) f[i].set(a[i][j]);
                f[i].set(n + 1);
            }else{
                fo(j, 1, a[i][0]) f[i].set(a[i][j]);
            }
        }
        fo(i, 1, n){
            fo(j, 1, n){
                if(f[i][j] && pos[j]){
                    f[i] ^= f[pos[j]];
                }
            }
            if(f[i].any()) pos[f[i]._Find_first()] = i;
        }
        memset(ans, 0xff, sizeof(ans));
        fo(i, 1, n) if(!pos[i]) ans[i] = 0;
        fd(i, n, 1) if(pos[i]){
            int x = f[pos[i]][n + 1];
            fo(j, 1, n){
                if(f[pos[i]][j] && ~ans[j]){
                    x ^= ans[j];
                }
            }
            ans[i] = x;
        }
        if(!check()) return wrs("Impossible"), pc('\n'), void();
        int cnt = 0; fo(i, 1, n) cnt += ans[i];
        wr(cnt), pc('\n');
        fo(i, 1, n) if(ans[i]) wr(i), pc(' ');
        return;
    }
}
```
