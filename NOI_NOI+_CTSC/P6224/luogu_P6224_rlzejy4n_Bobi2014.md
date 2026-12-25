这是一道~~可癌~~的~~毒瘤~~题目。

### 前置知识

- [cdq 分治](https://www.luogu.com.cn/article/nl6r7elc)
- [[Violet] 天使玩偶/SJY摆棋子](https://www.luogu.com.cn/problem/P4169)
- [离散化](https://oi-wiki.org/misc/discrete/)

### 思路

学完后你就会发现这道题和 P4196 简直一摸一样，只需要在树状数组上维护最大值和最小值，答案也维护最大和最小值，但是需要将 $y$ 离散化，所以在结构体里新建一个变量 $posy$ 用于存储离散化后的 $y$，不能使用 `unordered_map` 和 `map`，否则会 TLE。

时间复杂度 $O(n \log^{2} n)$。

> 十年 OI 一场空，不开 long long 见祖宗。

### Code


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 2e5 + 5,inf = 1e18;
struct node{
    int ti,x,y,pos,pos_y;
    char opt;
} e1[N],e2[N],e3[N],e4[N],t[N];
int n,m,Q,cnt,qcnt,ti,tot,minn[N],maxx[N];
vector<int> num;
char opt[N];
namespace Bit{
    int minn[N],maxx[N];
    void build(){
        for(int i = 1;i <= m;i ++){
            minn[i] = inf;
            maxx[i] = -inf;
        }
    }
    void update(int x,int v){
        for(;x <= m;x += x & -x){
            minn[x] = min(minn[x],v);
            maxx[x] = max(maxx[x],v);
        }
    }
    void clear(int x){
        for(;x <= m;x += x & -x){
            minn[x] = inf;
            maxx[x] = -inf;
        }
    }
    int query_max(int x){
        int res = -inf;
        for(;x > 0;x -= x & -x){
            res = max(res,maxx[x]);
        }
        return res;
    }
    int query_min(int x){
        int res = inf;
        for(;x > 0;x -= x & -x){
            res = min(res,minn[x]);
        }
        return res;
    }
}
char get(){
    static char buf[1 << 20],*p1 = buf,*p2 = buf;
    if(p1 == p2){
        p2 = (p1 = buf) + fread(buf,1,1 << 20,stdin);
        if(p1 == p2){
            return EOF;
        }
    }
    return *p1 ++;
}
int read(){
    int res = 0;
    char c = get();
    while(c < '0' or c > '9'){
        c = get();
    }
    while(c >= '0' and c <= '9'){
        res = (res << 1) + (res << 3) + (c ^ '0');
        c = get();
    }
    return res;
}
char read_c(){
    char c = get();
    while(c < '0' or c > '9'){
        c = get();
    }
    return c;
}
void write(int x){
    if(x < 0){
        putchar('-');
        x = -x;
    }
    if(x > 9){
        write(x / 10);
    }
    putchar(x % 10 + '0');
}
void cdq(int l,int r){
    if(l == r){
        return;
    }
    int mid = (l + r) >> 1;
    cdq(l,mid);
    cdq(mid + 1,r);
    int p = l,q = mid + 1,tot = 0;
    while(p <= mid and q <= r){
        if(e1[p].x <= e1[q].x){
            if(e1[p].opt == '1'){
                Bit::update(e1[p].pos_y,e1[p].x + e1[p].y);
            }
            t[++tot] = e1[p ++];
        }else{
            if(e1[q].opt == '2'){
                minn[e1[q].pos] = min(minn[e1[q].pos],e1[q].y + e1[q].x - Bit::query_max(e1[q].pos_y));
            }
            if(e1[q].opt == '3'){
                maxx[e1[q].pos] = max(maxx[e1[q].pos],e1[q].y + e1[q].x - Bit::query_min(e1[q].pos_y));
            }
            t[++tot] = e1[q ++];
        }
    }
    while(p <= mid){
        if(e1[p].opt == '1'){
            Bit::update(e1[p].pos_y,e1[p].x + e1[p].y);
        }
        t[++tot] = e1[p ++];
    }
    while(q <= r){
        if(e1[q].opt == '2'){
            minn[e1[q].pos] = min(minn[e1[q].pos],e1[q].y + e1[q].x - Bit::query_max(e1[q].pos_y));
        }
        if(e1[q].opt == '3'){
            maxx[e1[q].pos] = max(maxx[e1[q].pos],e1[q].y + e1[q].x - Bit::query_min(e1[q].pos_y));
        }
        t[++tot] = e1[q ++];
    }
    for(int i = l;i <= mid;i ++){
        if(e1[i].opt == '1'){
            Bit::clear(e1[i].pos_y);
        }
    }
    for(int i = l;i <= r;i ++){
        e1[i] = t[i - l + 1];
    }
    p = l,q = mid + 1,tot = 0;
    while(p <= mid and q <= r){
        if(e2[p].x <= e2[q].x){
            if(e2[p].opt == '1'){
                Bit::update(m - e2[p].pos_y + 1,e2[p].x - e2[p].y);
            }
            t[++tot] = e2[p ++];
        }else{
            if(e2[q].opt == '2'){
                minn[e2[q].pos] = min(minn[e2[q].pos],e2[q].x - e2[q].y - Bit::query_max(m - e2[q].pos_y + 1));
            }
            if(e2[q].opt == '3'){
                maxx[e2[q].pos] = max(maxx[e2[q].pos],e2[q].x - e2[q].y - Bit::query_min(m - e2[q].pos_y + 1));
            }
            t[++tot] = e2[q ++];
        }
    }
    while(p <= mid){
        if(e2[p].opt == '1'){
            Bit::update(m - e2[p].pos_y + 1,e2[p].x - e2[p].y);
        }
        t[++tot] = e2[p ++];
    }
    while(q <= r){
        if(e2[q].opt == '2'){
            minn[e2[q].pos] = min(minn[e2[q].pos],e2[q].x - e2[q].y - Bit::query_max(m - e2[q].pos_y + 1));
        }
        if(e2[q].opt == '3'){
            maxx[e2[q].pos] = max(maxx[e2[q].pos],e2[q].x - e2[q].y - Bit::query_min(m - e2[q].pos_y + 1));
        }
        t[++tot] = e2[q ++];
    }
    for(int i = l;i <= mid;i ++){
        if(e2[i].opt == '1'){
            Bit::clear(m - e2[i].pos_y + 1);
        }
    }
    for(int i = l;i <= r;i ++){
        e2[i] = t[i - l + 1];
    }
    p = l,q = mid + 1,tot = 0;
    while(p <= mid and q <= r){
        if(e3[p].x >= e3[q].x){
            if(e3[p].opt == '1'){
                Bit::update(e3[p].pos_y,e3[p].y - e3[p].x);
            }
            t[++tot] = e3[p ++];
        }else{
            if(e3[q].opt == '2'){
                minn[e3[q].pos] = min(minn[e3[q].pos],e3[q].y - e3[q].x - Bit::query_max(e3[q].pos_y));
            }
            if(e3[q].opt == '3'){
                maxx[e3[q].pos] = max(maxx[e3[q].pos],e3[q].y - e3[q].x - Bit::query_min(e3[q].pos_y));
            }
            t[++tot] = e3[q ++];
        }
    }
    while(p <= mid){
        if(e3[p].opt == '1'){
            Bit::update(e3[p].pos_y,e3[p].y - e3[p].x);
        }
        t[++tot] = e3[p ++];
    }
    while(q <= r){
        if(e3[q].opt == '2'){
            minn[e3[q].pos] = min(minn[e3[q].pos],e3[q].y - e3[q].x - Bit::query_max(e3[q].pos_y));
        }
        if(e3[q].opt == '3'){
            maxx[e3[q].pos] = max(maxx[e3[q].pos],e3[q].y - e3[q].x - Bit::query_min(e3[q].pos_y));
        }
        t[++tot] = e3[q ++];
    }
    for(int i = l;i <= mid;i ++){
        if(e3[i].opt == '1'){
            Bit::clear(e3[i].pos_y);
        }
    }
    for(int i = l;i <= r;i ++){
        e3[i] = t[i - l + 1];
    }
    p = l,q = mid + 1,tot = 0;
    while(p <= mid and q <= r){
        if(e4[p].x >= e4[q].x){
            if(e4[p].opt == '1'){
                Bit::update(m - e4[p].pos_y + 1,-(e4[p].y + e4[p].x));
            }
            t[++tot] = e4[p ++];
        }else{
            if(e4[q].opt == '2'){
                minn[e4[q].pos] = min(minn[e4[q].pos],-(e4[q].y + e4[q].x) - Bit::query_max(m - e4[q].pos_y + 1));
            }
            if(e4[q].opt == '3'){
                maxx[e4[q].pos] = max(maxx[e4[q].pos],-(e4[q].y + e4[q].x) - Bit::query_min(m - e4[q].pos_y + 1));
            }
            t[++tot] = e4[q ++];
        }
    }
    while(p <= mid){
        if(e4[p].opt == '1'){
            Bit::update(m - e4[p].pos_y + 1,-(e4[p].y + e4[p].x));
        }
        t[++tot] = e4[p ++];
    }
    while(q <= r){
        if(e4[q].opt == '2'){
            minn[e4[q].pos] = min(minn[e4[q].pos],-(e4[q].y + e4[q].x) - Bit::query_max(m - e4[q].pos_y + 1));
        }
        if(e4[q].opt == '3'){
            maxx[e4[q].pos] = max(maxx[e4[q].pos],-(e4[q].y + e4[q].x) - Bit::query_min(m - e4[q].pos_y + 1));
        }
        t[++tot] = e4[q ++];
    }
    for(int i = l;i <= mid;i ++){
        if(e4[i].opt == '1'){
            Bit::clear(m - e4[i].pos_y + 1);
        }
    }
    for(int i = l;i <= r;i ++){
        e4[i] = t[i - l + 1];
    }
}
signed main(){
    n = read();
    for(int i = 1,x,y;i <= n;i ++){
        x = read(),y = read();
        x ++,y ++;
        x = N - x + 1;
        e1[++cnt] = {0,x,y,0,0,'1'};
        e2[cnt] = e1[cnt];
        e3[cnt] = e1[cnt];
        e4[cnt] = e1[cnt];
        num.push_back(y);
    }
    Q = read();
    while(Q --){
        char op;
        op = read_c();
        if(op == '0'){
            e1[++cnt] = {++ti,0,0,0,0,'1'};
            e1[cnt].x = read();
            e1[cnt].y = read();
            e1[cnt].x ++,e1[cnt].y ++;
            e1[cnt].x = N - e1[cnt].x + 1;
            e2[cnt] = e1[cnt];
            e3[cnt] = e1[cnt];
            e4[cnt] = e1[cnt];
            num.push_back(e1[cnt].y);
        }else if(op == '1'){
            e1[++cnt] = {++ti,0,0,++qcnt,0,'2'};
            e1[cnt].x = read();
            e1[cnt].y = read();
            e1[cnt].x ++,e1[cnt].y ++;
            e1[cnt].x = N - e1[cnt].x + 1;
            e2[cnt] = e1[cnt];
            e3[cnt] = e1[cnt];
            e4[cnt] = e1[cnt];
            num.push_back(e1[cnt].y);
            opt[qcnt] = '2';
        }else{
            e1[++cnt] = {++ti,0,0,++qcnt,0,'3'};
            e1[cnt].x = read();
            e1[cnt].y = read();
            e1[cnt].x ++,e1[cnt].y ++;
            e1[cnt].x = N - e1[cnt].x + 1;
            e2[cnt] = e1[cnt];
            e3[cnt] = e1[cnt];
            e4[cnt] = e1[cnt];
            num.push_back(e1[cnt].y);
            opt[qcnt] = '3';
        }
    }
    sort(num.begin(),num.end());
    num.erase(unique(num.begin(),num.end()),num.end());
    m = num.size();
    for(int i = 1;i <= cnt;i ++){
        e1[i].pos_y = lower_bound(num.begin(),num.end(),e1[i].y) - num.begin() + 1;
        e2[i].pos_y = e1[i].pos_y;
        e3[i].pos_y = e1[i].pos_y;
        e4[i].pos_y = e1[i].pos_y;
    }
    sort(e1 + 1,e1 + cnt + 1,[](node a,node b){
        if(a.ti != b.ti){
            return a.ti < b.ti;
        }
        if(a.x != b.x){
            return a.x < b.x;
        }
        return a.y < b.y;
    });
    sort(e2 + 1,e2 + cnt + 1,[](node a,node b){
        if(a.ti != b.ti){
            return a.ti < b.ti;
        }
        if(a.x != b.x){
            return a.x < b.x;
        }
        return a.y > b.y;
    });
    sort(e3 + 1,e3 + cnt + 1,[](node a,node b){
        if(a.ti != b.ti){
            return a.ti < b.ti;
        }
        if(a.x != b.x){
            return a.x > b.x;
        }
        return a.y < b.y;
    });
    sort(e4 + 1,e4 + cnt + 1,[](node a,node b){
        if(a.ti != b.ti){
            return a.ti < b.ti;
        }
        if(a.x != b.x){
            return a.x > b.x;
        }
        return a.y > b.y;
    });
    for(int i = 1;i <= qcnt;i ++){
        minn[i] = inf;
        maxx[i] = -inf;
    }
    Bit::build();
    cdq(1,cnt);
    for(int i = 1;i <= qcnt;i ++){
        if(opt[i] == '2'){
            write(minn[i]);
            putchar('\n');
        }else{
            write(maxx[i]);
            putchar('\n');
        }
    }
    return 0;
}
```
