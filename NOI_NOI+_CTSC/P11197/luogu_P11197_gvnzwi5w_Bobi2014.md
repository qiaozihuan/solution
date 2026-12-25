这是一道~~可癌~~的~~毒瘤、卡常~~题。

### 前置知识

- [【模板】快速读入](https://www.luogu.com.cn/problem/P10815)
- [【模板】三维偏序（陌上花开）](https://www.luogu.com.cn/problem/P3810)

### 思路

其实条件 $1$ 并没有用，因为 $a$ 在所有的 $P(j)$ 中都在 $b$ 前面或 $b$ 在所有的 $P(j)$ 中都在 $a$ 前面中，$a$ 在 $T$ 中要么比 $b$ 后，要么前，也就是满足条件 $2$ 的 $(a,b)$ 与 $(b,a)$，其中有且只有 $1$ 组满足条件。

转化后就变成三位偏序的模板了，记得用快速读入。

### Code


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 5e5 + 5;
struct node{
    int a,b,c;
} e[N],t[N];
int n,ans;
namespace Bit{
    int cnt[N];
    void add(int x,int v){
        for(;x <= n;x += x & -x){
            cnt[x] += v;
        }
    }
    int query(int x){
        int res = 0;
        for(;x > 0;x -= x & -x){
            res += cnt[x];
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
    int x = 0,f = 1;
    char ch = get();
    while(ch < '0' or ch > '9'){
        if(ch == '-'){
            f = -1;
        }
        ch = get();
    }
    while(ch >= '0' and ch <= '9'){
        x = (x << 1) + (x << 3) + (ch ^ 48);
        ch = get();
    }
    return x * f;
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
    int p = l,q = mid + 1,cnt = 0;
    while(p <= mid and q <= r){
        if(e[p].b <= e[q].b){
            Bit::add(e[p].c,1);
            t[++cnt] = e[p ++];
        }else{
            t[++cnt] = e[q ++];
            ans += (Bit::query(e[q - 1].c));
        }
    }
    while(p <= mid){
        Bit::add(e[p].c,1);
        t[++cnt] = e[p ++];
    }
    while(q <= r){
        t[++cnt] = e[q ++];
        ans += (Bit::query(e[q - 1].c));
    }
    for(int i = l;i <= mid;i ++){
        Bit::add(e[i].c,-1);
    }
    for(int i = l;i <= r;i ++){
        e[i] = t[i - l + 1];
    }
}
signed main(){
    n = read();
    for(int i = 1;i <= n;i ++){
        read();
    }
    for(int i = 1;i <= n;i ++){
        e[read()].a = i;
    }
    for(int i = 1;i <= n;i ++){
        e[read()].b = i;
    }
    for(int i = 1;i <= n;i ++){
        e[read()].c = i;
    }
    sort(e + 1,e + n + 1,[](node x,node y){
        return x.a < y.a;
    });
    cdq(1,n);
    write(ans);
    return 0;
}
```
