分討好題。

首先，令 $q$ 為 $p$ 的逆排列，也就是 $p$ 中每個值對應的下標構成的排列，我們會發現當 $p_1=1$ 的時候對於每個 $i$ 滿足 $p_i\ne i$，則只需要對 $(1,i,q_i)$ 進行一次操作即可。這總共需要最多 $n-2$ 次，所以我們只需要在 $2$ 次操作以內讓 $p_1=1$ 即可。

然後，當 $p_1>2$ 的時候，如果在 $1$ 的右邊有一個比當前值小的數，設那個數是 $x$，則直接對 $(1,q_1,x)$ 進行一次操作即可。

剩下的情況比較難處理。當 $p_1=2$ 的時候，我們應該儘可能將 $2$ 移走。很顯然的一個思路，就是直接對 $(1,2,q_1)$ 進行一次操作，然後再用 $p_1>2$ 的方法進行操作。看似進行了 $3$ 次操作，但這樣成功地把 $2$ 歸位了，所以也是可行的。

但是如果 $p_2=1$，這種方法就不能用了。所以這時要想辦法把 $1$ 移到右邊去，然後就能給我們操作的空間。找到一個滿足 $p_i>p_{i+1}$ 位置，這時，就直接對 $(1,2,i)$ 進行一次操作，將 $1$ 移走，再來一次 $(1,2,i)$ 讓那個數當上首位，最後來一次 $(1,q_1,i+1)$ 直接讓 $1$ 當上首位。這時也成功移動好了。

然而，當數列為 `2 1 3 4 5 6 ...` 的時候，又失效了。所以這種情況直接特判，打個暴力可以發現最少步數方案為 $(1,2,3)\ (1,2,3)\ (1,2,4)\ (1,3,4)\ (1,2,4)$，記得判斷一下 $n=4,L=4$ 和 $n\le 3$ 的情況，然後就分討結束。~~確實情況有億點點多。~~

代碼：
```cpp
#include <bits/stdc++.h>
using namespace std;
int n, L, flag, p[2000005], q[2000005];
int main(){
    int T;
    cin >> T;
    while(T--){
        cin >> n >> L;
        for(int i = 1; i <= n; i++){
            cin >> p[i];
            q[p[i]] = i;
        }
        if(n == 4 && L == 4 && p[1] == 2 && p[2] == 1 && p[3] == 3 && p[4] == 4){
            cout << "-1\n";
            continue;
        }
        if(p[n] == 1 && n != 1){
            cout << "-1\n";
            continue;
        }
        if(n > 3){//直接用結論
            vector<pair<pair<int, int>, int> > ans;
            if(p[1] == 2){
                if(p[2] == 1){//相鄰
                    int maxn = 0;
                    for(int i = 3; i < n; i++){
                        if(p[i] > p[i + 1]) maxn = max(maxn, i);
                    }
                    if(maxn){//一定有一個數滿足p[i] > p[i + 1]
                        //(1, 2, maxn)
                        ans.push_back({{1, 2}, maxn});
                        int s = p[2], t = p[maxn];
                        swap(p[2], p[maxn]);
                        swap(q[s], q[t]);
                        //(1, 2, q[1])
                        ans.push_back({{1, 2}, q[1]});
                        s = p[1], t = p[2];
                        swap(p[1], p[2]);
                        swap(q[s], q[t]);
                        //(1, q[1], maxn + 1)
                        ans.push_back({{1, q[1]}, maxn + 1});
                        s = p[1], t = p[q[1]];
                        swap(p[1], p[q[1]]);
                        swap(q[s], q[t]);
                    }
                    else{
                        ans.push_back({{1, 2}, 3});
                        ans.push_back({{1, 2}, 3});
                        ans.push_back({{1, 2}, 4});
                        ans.push_back({{1, 3}, 4});
                        ans.push_back({{1, 2}, 4});
                        swap(p[1], p[2]);
                        swap(q[1], q[2]);
                    }
                }
                else{
                    if(q[n] < q[1]){
                        //(1, q[n], q[1])
                        ans.push_back({{1, q[n]}, q[1]});
                        int s = p[1], t = p[q[n]];
                        swap(p[1], p[q[n]]);
                        swap(q[s], q[t]);
                        //(1, q[1], n)
                        ans.push_back({{1, q[1]}, n});
                        s = p[1], t = p[q[1]];
                        swap(p[1], p[q[1]]);
                        swap(q[s], q[t]);//現在直接變成1開頭
                    }
                    else{
                        //(1, 2, q[n])
                        ans.push_back({{1, 2}, q[n]});
                        int s = p[2], t = p[q[n]];
                        swap(p[2], p[q[n]]);
                        swap(q[s], q[t]);
                        ans.push_back({{1, 2}, q[1]});
                        s = p[1], t = p[2];
                        swap(p[1], p[2]);
                        swap(q[s], q[t]);
                        ans.push_back({{1, q[1]}, n});
                        s = p[1], t = p[q[1]];
                        swap(p[1], p[q[1]]);
                        swap(q[s], q[t]);
                    }
                }
            }
            if(p[1] > 2){//第一個不是2也不是1
                int x = -1;
                for(int i = q[1] + 1; i <= n; i++){
                    if(p[i] < p[1]) x = i;
                }
                if(x != -1){//後面找小的直接換
                    //(1, q[1], x)
                    ans.push_back({{1, q[1]}, x});
                    int s = p[1], t = p[q[1]];
                    swap(p[1], p[q[1]]);
                    swap(q[s], q[t]);
                }
                else{//先找到2然後換到最後
                    //(1, q[2], n)
                    ans.push_back({{1, q[2]}, n});
                    int s = p[q[2]], t = p[n];
                    swap(p[q[2]], p[n]);
                    swap(q[s], q[t]);
                    //(1, q[1], n)
                    ans.push_back({{1, q[1]}, n});
                    s = p[1], t = p[q[1]];
                    swap(p[1], p[q[1]]);
                    swap(q[s], q[t]);
                }
            }
            //現在第一個位置無論如何都是1，直接亂搞
            for(int i = 2; i <= n; i++){
                if(p[i] != i){
                    //(1, i, q[i])
                    ans.push_back({{1, i}, q[i]});
                    int s = p[i], t = p[q[i]];
                    swap(p[i], p[q[i]]);
                    swap(q[s], q[t]);
                }
            }
            cout << "" << ans.size() << "\n";
            for(auto i : ans) cout << i.first.first << " " << i.first.second << " " << i.second << "\n";
            continue;
        }
        else if(n == 1){
            cout << "0\n";
            continue;
        }
        else if(n == 2){
            if(p[1] == 1) cout << "0\n";
            else cout << "-1\n";
            continue;
        }
        else if(n == 3){
            if(p[1] == 1 && p[2] == 2 && p[3] == 3) cout << "0\n";
            if(p[1] == 1 && p[2] == 3 && p[3] == 2) cout << "1\n1 2 3\n";
            if(p[1] == 2 && p[2] == 1 && p[3] == 3) cout << "-1\n";
            if(p[1] == 2 && p[2] == 3 && p[3] == 1) cout << "-1\n";
            if(p[1] == 3 && p[2] == 1 && p[3] == 2) cout << "2\n1 2 3\n1 2 3\n";
            if(p[1] == 3 && p[2] == 2 && p[1] == 1) cout << "-1\n";
        }
    }
    return 0;
}
```
