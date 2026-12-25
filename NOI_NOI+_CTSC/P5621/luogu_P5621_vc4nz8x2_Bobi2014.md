这是一道~~可癌~~的~~毒瘤~~题。

### 前置知识

- [四维偏序](https://www.luogu.com.cn/article/nl6r7elc)

### 思路

这是一道四维偏序模板，使用 cdq 套 cdq 套树状数组，在主函数里对 $a$ 进行排序，在 `cdq2` 中对 $b$ 进行排序，计算哪些是修改，哪些是查询，并打上标记，`cdq1` 就是三维偏序中的 `cdq` 了，只需要注意标记就可以了。

时间复杂度 $O(n \log^{3} n)$。

要注意细节，我列举了一些常犯的细节问题：

- 排序的函数按 $\mathrm{health}$、$\mathrm{energy}$、$\mathrm{attack}$、$\mathrm{defense}$ 排完后还要按 $\mathrm{collapse}$ 从大到小排序。hack 见 [hack 数据](https://www.luogu.com.cn/discuss/842514)，代码为
```cpp
bool cmpa(node a,node b){
    if(a.a != b.a){
        return a.a < b.a;
    }
    if(a.b != b.b){
        return a.b < b.b;
    }
    if(a.c != b.c){
        return a.c < b.c;
    }
    if(a.d != b.d){
        return a.d < b.d;
    }
    return a.w > b.w;
}
```
- $\mathrm{collapse}$ 有可能都是负数，此时至少选一个崩坏兽，hack 见 [hack 数据](https://www.luogu.com.cn/discuss/760770)，变量要初始化为 $-10^{8}$。

### Code


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 5e4 + 5,inf = 1e18;
struct node{
    int a,b,c,d,id,w;
    bool flag;
} e1[N],e2[N],e3[N];
int n,cnt,maxn,tmp[N],ans[N],maxx = -inf;
namespace Bit{
    int maxx[N];
    void init(){
        for(int i = 1;i <= maxn;i ++){
            maxx[i] = -inf;
        }
    }
    void update(int x,int v){
        for(;x <= maxn;x += x & -x){
            maxx[x] = max(maxx[x],v);
        }
    }
    void clear(int x){
        for(;x <= maxn;x += x & -x){
            maxx[x] = -inf;
        }
    }
    int query(int x){
        int res = -inf;
        for(;x > 0;x -= x & -x){
            res = max(res,maxx[x]);
        }
        return res;
    }
}
bool cmpa(node a,node b){
    if(a.a != b.a){
        return a.a < b.a;
    }
    if(a.b != b.b){
        return a.b < b.b;
    }
    if(a.c != b.c){
        return a.c < b.c;
    }
    if(a.d != b.d){
        return a.d < b.d;
    }
    return a.w > b.w;
}
bool cmpb(node a,node b){
    if(a.b != b.b){
        return a.b < b.b;
    }
    if(a.c != b.c){
        return a.c < b.c;
    }
    if(a.d != b.d){
        return a.d < b.d;
    }
    if(a.a != b.a){
        return a.a < b.a;
    }
    return a.w > b.w;
}
bool cmpc(node a,node b){
    if(a.c != b.c){
        return a.c < b.c;
    }
    if(a.d != b.d){
        return a.d < b.d;
    }
    if(a.a != b.a){
        return a.a < b.a;
    }
    if(a.b != b.b){
        return a.b < b.b;
    }
    return a.w > b.w;
}
void cdq1(int l,int r){
    if(l == r){
        return;
    }
    int mid = (l + r) >> 1;
    cdq1(l,mid);
    for(int i = l;i <= r;i ++){
        e3[i] = e2[i];
    }
    sort(e3 + l,e3 + mid + 1,cmpc);
    sort(e3 + mid + 1,e3 + r + 1,cmpc);
    int p = l,q = mid + 1,cnt = 0;
    while(p <= mid and q <= r){
        if(e3[p].c <= e3[q].c){
            if(e3[p].flag == false){
                Bit::update(e3[p].d,ans[e3[p].id]);
            }
            p ++;
        }else{
            if(e3[q].flag == true){
                ans[e3[q].id] = max(ans[e3[q].id],Bit::query(e3[q].d) + e3[q].w);
            }
            q ++;
        }
    }
    while(p <= mid){
        if(e3[p].flag == false){
            Bit::update(e3[p].d,ans[e3[p].id]);
        }
        p ++;
    }
    while(q <= r){
        if(e3[q].flag == true){
            ans[e3[q].id] = max(ans[e3[q].id],Bit::query(e3[q].d) + e3[q].w);
        }
        q ++;
    }
    for(int i = l;i <= mid;i ++){
        if(e3[i].flag == false){
            Bit::clear(e3[i].d);
        }
    }
    cdq1(mid + 1,r);
}
void cdq2(int l,int r){
    if(l == r){
        return;
    }
    int mid = (l + r) >> 1;
    cdq2(l,mid);
    for(int i = l;i <= r;i ++){
        e2[i] = e1[i];
        e2[i].flag = (i > mid);
    }
    sort(e2 + l,e2 + r + 1,cmpb);
    cdq1(l,r);
    cdq2(mid + 1,r);
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin >> n;
    memset(ans,-127,sizeof(ans));
    for(int i = 1;i <= n;i ++){
        cin >> e1[i].a >> e1[i].b >> e1[i].c >> e1[i].d >> e1[i].w;
        tmp[i] = e1[i].d;
        maxx = max(maxx,e1[i].w);
    }
    sort(tmp + 1,tmp + n + 1);
    maxn = unique(tmp + 1,tmp + n + 1) - tmp - 1;
    for(int i = 1;i <= n;i ++){
        e1[i].d = lower_bound(tmp + 1,tmp + maxn + 1,e1[i].d) - tmp;
    }
    sort(e1 + 1,e1 + n + 1,cmpa);
    for(int i = 1;i <= n;i ++){
        if(e1[i].a == e1[cnt].a and e1[i].b == e1[cnt].b and e1[i].c == e1[cnt].c and e1[i].d == e1[cnt].d){
            if(e1[i].w <= 0){
                continue;
            }
            e1[cnt].w += e1[i].w;
            maxx = max(maxx,e1[cnt].w);
            continue;
        }
        e1[++cnt] = e1[i];
    }
    for(int i = 1;i <= cnt;i ++){
        e1[i].id = i;
        ans[i] = e1[i].w;
    }
    Bit::init();
    cdq2(1,cnt);
    for(int i = 1;i <= cnt;i ++){
        maxx = max(maxx,ans[i]);
    }
    cout << maxx;
    return 0;
}
```
