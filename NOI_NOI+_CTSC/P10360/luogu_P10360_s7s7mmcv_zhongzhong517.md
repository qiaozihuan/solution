看到这个题，首先直接打上一个 $O(2^n\times(n+m))$ 的暴搜，然后发现 $n\le 35$，很明显的折半搜索特征。然而由于操作太过抽象，无法通过折半搜索优化，只能用别的了。

我们又注意到模数是 $2$，所以如果推出两个状态相同，则可以不管。

假设一开始都是未知的，记作 `?`。

对于每个操作，有以下几种情况：
- 两端都是 `?`  
  可以为 `0 0`，`0 1`，`1 0`，`1 1`。但是 `0 1` 和 `1 0` 都会变成 `0 1`，所以两种方案相抵，只需要走 `0 0` 和 `1 1`。
- 一端是 `?`  
  这种情况如果剩下的是 0，则一定在左边；如果是 1，则一定在右边。所以确定 0 或 1 的位置，另一个作为 `?` 继续转移。
- 两端都不是 `?`
  按题意模拟即可。

最后的难点是算答案。由于可能有 `?` 干扰，所以我们枚举每一个没有 `0` 的区间，如果这个区间包含所有 1，则将这段区间长度的答案加一。

代码：
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int n, m, a[1005], b[1005], f[1005], cnt[1005];
void dfs(int x){
    if(x > m){
        int c = 0;
        for(int i = 1; i <= n; i++) c += (f[i] == 1);
        for(int i = 1; i <= n; i++){
            int c2 = 0;
            for(int j = i; j <= n; j++){
                if(f[j] == 0) break;
                c2 += (f[j] == 1);
                if(c2 == c) cnt[j - i + 1] ^= 1;
            }
        }
        return;
    }
    if(f[a[x]] == 2 && f[b[x]] == 2){
        f[a[x]] = f[b[x]] = 0;
        dfs(x + 1);
        f[a[x]] = f[b[x]] = 1;
        dfs(x + 1);
        f[a[x]] = f[b[x]] = 2;
    }
    else if(f[a[x]] == 2 || f[b[x]] == 2){
        if(f[a[x]] == 0 || f[b[x]] == 1) dfs(x + 1);
        if(f[a[x]] == 1){
            f[a[x]] = 2;
            f[b[x]] = 1;
            dfs(x + 1);
            f[a[x]] = 1;
            f[b[x]] = 2;
        }
        if(f[b[x]] == 0){
            f[a[x]] = 0;
            f[b[x]] = 2;
            dfs(x + 1);
            f[a[x]] = 2;
            f[b[x]] = 0;
        }
    }
    else{
        if(f[a[x]] == f[b[x]]) dfs(x + 1);
        else if(f[a[x]] == 1) swap(f[a[x]], f[b[x]]), dfs(x + 1), swap(f[a[x]], f[b[x]]);
        else dfs(x + 1);
    }
}
signed main(){
    cin >> n >> m;
    for(int i = 1; i <= m; i++) cin >> a[i] >> b[i];
    for(int i = 1; i <= n; i++) f[i] = 2;
    dfs(1);
    for(int i = 1; i <= n; i++) cout << cnt[i] % 2 << " ";
    return 0;
}
```
