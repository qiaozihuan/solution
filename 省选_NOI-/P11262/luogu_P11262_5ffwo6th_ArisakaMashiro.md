**另一种不需要哈希的莫队做法！**

简单翻译题干，即求这两个区间中是否仅有一个不同的数字。

我们令第一个区间所包含的所有数所组成的多重集为 $A$，第二个区间所包含的所有数所组成的多重集为 $B$，则原问题可以转化为下面这个式子的判定：

$$|A \cap B| = |A| - 1$$

注意到这个式子的形式与[P4688](https://www.luogu.com.cn/problem/P4688)中求三个区间交集的形式如出一辙，我们可以使用与 P4688 中相同的套路解决此题。

具体地，我们首先对数列进行离散化。但与寻常离散化不同的是，一个数离散化后的值为原数列 $a$ 中比它要小的数的数量（其实就是不去重）。

若将离散化之后得到的值当作下标，数组中会将连续一段区间中的值保留，它们皆代表同一个值。也就是说，我们相当于为一种数保留了一个区间。

我们将一个数加入莫队时，将其放到离散化为其保留的区间中最靠前的那一个空位，那么一种数在这段区间内就是连续的。从莫队中删除时同理，只需将最靠右的那个数删去即可。

那么求两个数组的交集也便非常简单了，只需从头到尾扫一遍，如果两个数组上的该位置都有数，则取交之后的数组的该位置上亦有值。

但是使用数组内存会爆炸，所以使用 bitset 优化空间复杂度。同时因为 bitset 本身就支持按位与操作，也能帮我们省下一些代码。

当然，就算换成 bitset，$n,m \le 10^5$ 也会 MLE。

这个时候就要用到分组询问了：我们把 $10^5$ 次询问拆成两个 $5 \times 10^4$ 的询问，这样就可以减少一半的内存开销。

时间复杂度近似 $O(n \sqrt{n})$，但带着比较大的常数，最大的点跑了950ms，建议搭配卡常技巧食用。

代码如下（本人代码习惯不是很好）：


```cpp
#include<algorithm>
#include<iostream>
#include<unordered_map>
#include<bitset>
#include<cstring>
#include<cmath>
using namespace std;
unordered_map<int, int> umap;
bitset<100010> aka[51000], pre;
int n, m, val[300000], alln[300000], eve, lst;
int app_cnt[300000], siz, ans[300000], vis[300000];
struct que{
    int l, r, id;
    bool operator <(const que a)const{
        if(a.l / siz == l / siz){
            return a.r > r;
        }
        return a.l / siz > l / siz;
    }
} alla[2000000];
void add_q(int x){
    pre[x + app_cnt[x]] = 1;
    app_cnt[x]++;
}
void minus_q(int x){
    app_cnt[x]--;
    pre[x + app_cnt[x]] = 0;
}
void work(int t){
    siz = sqrt(t * 2);
    for(int i = 1; i <= t; i++){
        cin >> alla[i * 2].l >> alla[i * 2].r >> alla[i * 2 - 1].l >> alla[i * 2 - 1].r;
        alla[i * 2].id = alla[i * 2 - 1].id = i;
        ans[i] = alla[i * 2].r - alla[i * 2].l;
    }
    pre.reset();
    memset(vis, 0, sizeof(vis));
    memset(app_cnt, 0, sizeof(app_cnt));
    sort(alla + 1, alla + 1 + t * 2);
    int l = 1, r = 0;
    for(int i = 1; i <= t * 2; i++){
        //注意，此处莫队必须先执行add操作再执行minus操作，否则可能出现 l > r 的情况导致bitset炸掉
        while(l > alla[i].l){
            l--;
            add_q(val[l]);
        }
        while(r < alla[i].r){
            r++;
            add_q(val[r]);
        }
        while(l < alla[i].l){
            minus_q(val[l]);
            l++;
        }
        while(r > alla[i].r){
            minus_q(val[r]);
            r--;
        }
        if(!vis[alla[i].id]){
            aka[alla[i].id] = pre;
            vis[alla[i].id] = 1;
        }
        else{
            aka[alla[i].id] &= pre;
        }
    }
    for(int i = 1; i <= t; i++){
        if(aka[i].count() == ans[i]){
            cout << "DA" << '\n';
        }
        else{
            cout << "NE" << '\n';
        }
    }
}
int main(){
    cin >> n >> m;
    for(int i = 1; i <= n; i++){
        cin >> val[i];
        alln[i] = val[i];
    }
    sort(alln + 1, alln + 1 + n);
    lst = m;
    for(int i = 1; i <= n; i++){
        if(alln[i - 1] != alln[i]){
            umap[alln[i]] = i;
        }
    }
    for(int i = 1; i <= n; i++){
        val[i] = umap[val[i]];
    }
    while(lst){
        if(lst > (m / 2) + 1){
            work((m / 2) + 1);
            lst -= (m / 2) + 1;
        }
        else{
            work(lst);
            lst = 0;
        }
    }
}
```
