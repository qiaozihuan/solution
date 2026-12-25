比较好的构造题。

首先，我们肯定是希望 $a_n\ge0$ 的，因为这个时候让每个点都连向 $n$ 一定最优，而且这是一定连通的。这种情况下，只需要从后往前扫所有正数，再从前往后扫所有负数，要构造的排列 $p$ 就是扫的顺序。然后使用树状数组算一下答案即可。

但是，一旦 $a_n<0$，这种连边方法立即失效，所以我们需要强制让最后一堆 $a_i<0$ 的点全都和前面的有连边，或者和后面的与前面有连边的点有连边。很明显让后缀最小值和前面连边，后缀最小值前面的点和后缀最小值连边最优。还要让连边数尽可能小。所以要赋值为次大值。

所以我们从另一个视角看前面的方法，相当于维护一个双端队列，遇到正数插到最前面，遇到负数插到最后面，然后双端队列从左往右构成的排列就是 $p$ 的逆排列。至于赋值为次大值，弹出队尾，将当前值插入队尾，再把原队尾丢进去就做完了。

代码：
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int T, n, L, tot, a[200005], p[200005], maxn[200005], maxi[200005], lg[200005], st[200005][20], id[200005][20];
class BIT{
    private:
    int tr[200005];
    int lowbit(int x){
        return x & (-x);
    }
    public:
    void init(){
        for(int i = 1; i <= n; i++) tr[i] = 0;
    }
    void update(int x, int k){
        for(int i = x; i <= n; i += lowbit(i)) tr[i] += k;
    }
    int query(int l, int r){
        int sum = 0;
        for(int i = r; i > 0; i -= lowbit(i)) sum += tr[i];
        for(int i = l - 1; i > 0; i -= lowbit(i)) sum -= tr[i];
        return sum;
    }
};
BIT tr;
signed main(){
    cin >> T;
    while(T--){
        cin >> n;
        for(int i = 1; i <= n; i++){
            cin >> a[i];
            st[i][0] = a[i];
            id[i][0] = i;
        }
        for(int i = 2; i <= n; i++) lg[i] = lg[i / 2] + 1;
        for(int len = 1; len <= lg[n]; len++){
            for(int i = 1; i + (1 << len) - 1 <= n; i++){
                if(st[i + (1 << len - 1)][len - 1] >= st[i][len - 1]){
                    st[i][len] = st[i + (1 << len - 1)][len - 1];
                    id[i][len] = id[i + (1 << len - 1)][len - 1];
                }
                else{
                    st[i][len] = st[i][len - 1];
                    id[i][len] = id[i][len - 1];
                }
            }
        }
        int R = 0;
        for(int i = n; i >= 1; i--){
            if(a[i] >= 0){
                R = i;
                break;
            }
        }
        deque<int> q;
        for(int i = 1; i <= R; i++){
            if(a[i] >= 0) q.push_front(i);
            else q.push_back(i);
        }
        int pos = R;
        while(1){
            if(pos == n) break;
            int l = pos + 1, r = n;
            int len = lg[r - l + 1];
            if(st[r - (1 << len) + 1][len] >= st[l][len]) pos = id[r - (1 << len) + 1][len];
            else pos = id[l][len];
            int t = 0;
            if(!q.empty()){
                t = q.back();
                q.pop_back();
            }
            q.push_back(pos);
            if(t) q.push_back(t);
            for(int i = l; i < pos; i++) q.push_back(i);
            if(pos == n) break;
        }
        int cnt = 1;
        while(!q.empty()){
            p[q.front()] = cnt;
            q.pop_front();
            cnt++;
        }
        tr.init();
        int ans = 0;
        for(int i = 1; i <= n; i++){
            ans += tr.query(p[i] + 1, n) * a[i];
            tr.update(p[i], 1);
        }
        cout << ans << "\n";
        for(int i = 1; i <= n; i++) cout << p[i] << " ";
        cout << "\n";
    }
    return 0;
}
```
