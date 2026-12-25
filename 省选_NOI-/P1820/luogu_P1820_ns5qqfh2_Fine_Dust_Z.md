青题出来后第一个蓝，也是轻松最优解（暂时是）。

:::info[关于题面]

麻将都会玩吧？

这本质就是雀麻，只是胡牌方式比普通雀麻多了几个面。

:::

我们发现一个性质：三个相同的顺子一定可以转化为三个相同的刻子，所以关于一个数与其他数组成刻子，最多也只能组成 $6$ 个。

那么我们可以考虑将某个牌面值为 $x$ 的值加一，去判断是否可以胡牌，时间复杂度为 $O(n^2)$。

我们思考如何优化，我们考虑能不能胡牌主要取决于我们消除所有的顺子和刻子后是否存在当前摸得这张牌可以和剩下的牌组成刻子、顺子或雀子的情况，如果存在且消除了这对刻子、顺子或雀子后不剩牌就说明这副牌胡了。

那么我们预处理出所有和 $x$ 有关的顺子个数情况以及对应的雀子使用情况，我们就可以做到 $O(n)$ 的预处理和 $O(1)$ 的判断。

我们怎么处理呢？定义 $dp_{i,x,y,id}$ 为牌面第 $i$ 的牌当前有 $x$ 个 $(x-1,x,x+1)$ 的顺子，$y$ 个 $(x,x+1,x+2)$ 的顺子，以及使用了 $id$ 个雀子。

那么我们就有 
$$dp_{i,q,(cnt_i - p - q)\mod3,0} = dp_{i \pm 1,p,q,0}$$
和
$$dp_{i,q,(cnt_i - p - q)\mod3,1} = dp_{i \pm 1,p,q,1}$$
以及
$$dp_{i,q,(cnt_i - p - q - 2)\mod3,1} = dp_{i \pm 1,p,q,0}$$
。

正着反着跑一遍求解 $i+1$ 和 $i-1$ 的两个情况。

如何判断有解呢，我们只需要枚举所有关于 $x$ 的顺子使用量，让后判断是否使用了雀子，如果使用了雀子则 $x$ 一张不剩就说明有解，反之如果 $x$ 剩了两张就说明有解。

:::info[为什么我的跑的更快]
分两个点：
1. 如果 $(k \mod 3) \ne 1$ 就说明无解，~~这应该不用证明吧。~~
2. 如果跑出来解了就直接停止循环。
:::

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 200005;
int n, k;
int cnt[MAXN];
bool dp_1[MAXN][3][3][2];
bool dp_2[MAXN][3][3][2]; 

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    
    cin >> n >> k;
    if(k%3!=1){
    	puts("QAQ");
    	return 0;
	}
    for (int i = 0; i < k; i++) {
        int x;
        cin >> x;
        cnt[x]++;
    }
    
    dp_1[0][0][0][0] = true;
    
    for (int i = 1; i <= n; i++) {
        for (int p = 0; p < 3; p++) {
            for (int q = 0; q < 3; q++) {
                for (int id0 = 0; id0 < 2; id0++) {
                    if (!dp_1[i-1][p][q][id0]) continue;
                    int a = cnt[i] - p - q;
                    if (a < 0) continue;
                    if (id0 == 0) {
                        int r = a % 3;
                        dp_1[i][q][r][0] = true;
                        if (a >= 2) {
                            int r2 = (a - 2) % 3;
                            dp_1[i][q][r2][1] = true;
                        }
                    } else {
                        int r = a % 3;
                        dp_1[i][q][r][1] = true;
                    }
                }
            }
        }
	}
    
    dp_2[n+1][0][0][0] = true;
    
    for (int i = n; i >= 1; i--) {
        for (int p = 0; p < 3; p++) {
            for (int q = 0; q < 3; q++) {
                for (int id0 = 0; id0 < 2; id0++) {
                    if (!dp_2[i+1][p][q][id0]) continue;
                    int a = cnt[i] - p - q;
                    if (a < 0) continue;
                    if (id0 == 0) {
                        int r = a % 3;
                        dp_2[i][q][r][0] = true;
                        if (a >= 2) {
                            int r2 = (a - 2) % 3;
                            dp_2[i][q][r2][1] = true;
                        }
                    } else {
                        int r = a % 3;
                        dp_2[i][q][r][1] = true;
                    }
                }
            }
        }
    }
    
    vector<int> ans;
    
    for (int x = 1; x <= n; x++) {
        cnt[x]++; 
        
        bool flag = false;
        for (int p1 = 0; p1 < 3 && !flag; p1++) {
            for (int q1 = 0; q1 < 3 && !flag; q1++) {
                if (!dp_1[x-1][p1][q1][0] && !dp_1[x-1][p1][q1][1]) continue;
                for (int q2 = 0; q2 < 3 && !flag; q2++) {
                    for (int q3 = 0; q3 < 3 && !flag; q3++) {
                        if (!dp_2[x+1][q2][q3][0] && !dp_2[x+1][q2][q3][1]) continue;
                        
                        int a = cnt[x] - p1 - q1 - q2 - q3;
                        
                        if (a < 0) continue;
                        
                        int r = a % 3;
                        
                        for (int id_1 = 0; id_1 < 2; id_1++) {
                            if (!dp_1[x-1][p1][q1][id_1]) continue;
                            for (int id_2 = 0; id_2 < 2; id_2++) {
                                if (!dp_2[x+1][q2][q3][id_2]) continue;
                                
                                int total_id = id_1 + id_2;
                                
                                if (total_id == 0) {
                                    if (a >= 2 && (a - 2) % 3 == 0) {
                                        flag = true;
                                    }
                                } else if (total_id == 1) {
                                    if (r == 0) {
                                        flag = true;
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
        
        if (flag) {
            ans.push_back(x);
        }
        
        cnt[x]--;
    }
    
    if (ans.empty()) {
        cout << "QAQ\n";
    } else {
        for (int i = 0; i < ans.size(); i++) {
            if (i > 0) cout << " ";
            cout << ans[i];
        }
        cout << "\n";
    }
    
    return 0;
}
```
:::
