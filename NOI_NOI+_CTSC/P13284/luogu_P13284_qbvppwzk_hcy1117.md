## 前言

666，暴搜加剪枝就能过。

## 思路

首先直接暴搜肯定是 $O(n!)$ 的，我们考虑把明显不合法的情况剪掉。

1. 当我们搜到任意一个状态时，没被使用的钥匙数量（包括没被打开的箱子里的）肯定要大于等于需要用的数量（~~生活常识~~）。
2. 考虑剪完上面情况后还有可能不合法，举个例子：

   两个箱子，初始没有钥匙，第一个箱子需要 1 号钥匙开，箱子里是 2 号钥匙；第二个箱子需要 2 号钥匙开，箱子里是 1 号钥匙。

   这个情况可以通过剪枝一，但显然不合法，思考它的形式发现不合法的原因是两个箱子互锁了，都拿不到钥匙开，也就是说存在某个箱子不管怎要都拿不到自己需要的钥匙。

   考虑如何判掉这种情况，你不考虑钥匙的消耗，每次直接 bfs, 只要有这个钥匙就暂且判定箱子可达并加入箱子里的钥匙。

搞完这两个剪枝后我们的程序就已经跑得飞快了，反正是能过的。

如果要让它真正指达到指数级别必须同时满足下列条件：

| 条件 | 说明                      |
| -- | ----------------------- |
| 1  | DFS 会优先走一条“深到最底才被剪枝”的分支 |
| 2  | 回溯后还存在另一条同样深但被剪枝的次优分支   |
| 3  | 如此反复到指数级                |
| 4  | 所有中间状态对与两个剪枝都要判成“可行”    |

在本题数据范围下，上述 1-4 几乎不可同时满足。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int INF = 1e9 + 1;
template<typename T> inline void chkmax(T& x,T y){ (x < y) && (x = y); }
template<typename T> inline void chkmin(T& x,T y){ (x > y) && (x = y); }
namespace my {
    const int N = 205;
    int k,n;
    int a[N];
    vector<int> c[N];
    int hav[N];
    bool f[N];
    vector<int> ans;
    int cnt[N],nee[N];
    inline bool check1(){
        for(int i = 1;i <= 200;i++) cnt[i] = hav[i],nee[i] = 0;
        for(int i = 1;i <= n;i++){
            if(f[i]) continue;
            nee[a[i]] ++; for(int j : c[i]) cnt[j] ++;
        }
        for(int i = 1;i <= 200;i++) if(cnt[i] < nee[i]) return 0;
        return 1;
    }
    bool vis[N];
    inline bool check2(){
        for(int i = 1;i <= n;i++) vis[i] = f[i];
        for(int i = 1;i <= 200;i++) cnt[i] = hav[i];
        while(1){
            bool fl = 0;
            for(int i = 1;i <= n;i++)
                if(!vis[i] && cnt[a[i]]){
                    vis[i] = fl = 1; for(int j : c[i]) cnt[j] ++;
                }
            if(!fl) break;
        }
        for(int i = 1;i <= n;i++) if(!vis[i]) return 0; 
        return 1;
    }
    inline bool dfs(int stp){
        if(stp == n + 1) return 1;
        if(!check1() || !check2()) return 0;
        for(int i = 1;i <= n;i++){
            if(f[i] || !hav[a[i]]) continue; 
            hav[a[i]] --; for(int j : c[i]) hav[j] ++;
            f[i] = 1,ans.push_back(i);
            if(dfs(stp + 1)) return 1;
            f[i] = 0,ans.pop_back();
            hav[a[i]] ++; for(int j : c[i]) hav[j] --;
        }
        return 0;
    }
    inline void clear(){
        ans.clear();
        for(int i = 0;i <= n;i++) c[i].clear(),f[i] = 0;
        for(int i = 1;i <= 200;i++) hav[i] = 0;
    }
    inline void main(){
        clear();
        cin >> k >> n;
        while(k --){ int x; cin >> x,hav[x] ++,c[0].push_back(x); }
        for(int i = 1;i <= n;i++){
            cin >> a[i] >> k;
            while(k --){ int x; cin >> x,c[i].push_back(x); }
        }
        if(dfs(1)){
            for(int i : ans) cout << i << " "; cout << "\n";
        }
        else cout << "IMPOSSIBLE\n";
    }
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    int t; cin >> t;
    for(int i = 1;i <= t;i++){
        cout << "Case #" << i << ": ";
        my::main();
    }
    return 0;
}
```
