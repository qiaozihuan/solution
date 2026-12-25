# 题解：P8696 [蓝桥杯 2019 国 A] 分考场
本篇文章仅供树套树的思想参考，由于常熟过大并无法通过本题。  
~~为什么有树套树的标签时间限制就只有一秒~~  
[题目传送门](https://www.luogu.com.cn/problem/P8696)
## 前置芝士
* 树套树 [3380](https://www.luogu.com.cn/problem/P3380)
* 合并果子 [P1090](https://www.luogu.com.cn/problem/P1090)
## 题目大意
将区间的数分成 $k$ 份，使得每份的平均值的平均值最大。需支持单调修改。
## 解题思路
采用树套树维护。  
查询的答案为：  
:::align{center}
$\LARGE\frac{T+\frac{S-T}{r-l-k+2}}{k}$。
:::
其中 $T$ 为区间中的所有数之和，$S$ 为区间的前 $k-1$ 大的数的和。
::::info[证明]
首先把问题转化一下，就是要使得 $k$ 个集合的平均值之和最大。  
我们把区间中的数字排序。然后我们知道 $\large\frac{\bar{A}+\bar{B}}{2}\normalsize=\overline{A+B}$。所以我们可以把询问看成类似合并果子的问题，每两个数字合并为两个数的平均值，直到只剩下 $k$ 个数，要使得最终的数字的和最大。将其转化为代价的问题，每次合并的代价为 原来的两个数之和 $-$ 合并后的平均值，即 $a+b-\frac{a+b}{2}=\frac{a+b}{2}$。根据合并果子的问题，我们每次合并必然是用最小的两个数合并，即第一小和第二小的，而合并之后的数肯定不会超过原来第二小的数，即合并之后的数依然是最小的数，所以合并过程所选的数肯定是区间中一段连续的最小的数，即最小的 $l-r-k+2$个数，其余的数字单独一个集合。  
可以设想一下，因为合并两个数字肯定会使总和变小，两个数字越大损失的越多，所以这样的方案一定是最优的。
::::
::::success[80pts Code]
```cpp
#include<bits/stdc++.h>
#ifndef ONLINE_JUDGE
    #define gc() getchar()
#else
    char buf[1<<20],*p1,*p2;
    #define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin)),p1==p2?EOF:*p1++)
#endif
#define pushup(node) t[node].val=t[t[node].ls].val+t[t[node].rs].val,t[node].sum=t[t[node].ls].sum+t[t[node].rs].sum
#define ll long long
using namespace std;
int read(){
    int x=0,c=gc();
    while(c=='\n'||c==' '||c=='\r') c=gc();
    while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=gc();
    return x;
}
const int N=2e5+5,M=1.7e7;
int n,m,a[N],rt[N],tot,lsh[N<<1],len;
struct Tree{
    ll val,sum;
	int ls,rs;
}t[M];
struct Qeury{
    int op,x,y,k;
}q[N];
int tl[40],tr[40],sum,cnt;
void update(int l,int r,int &node,int p,int c){
    if(!node) node=++tot;
    if(l==r){
      t[node].val+=c;
      t[node].sum+=1LL*c*lsh[p];
      return ;
    }
    int mid=l+r>>1;
    if(p<=mid) update(l,mid,t[node].ls,p,c);
    else update(mid+1,r,t[node].rs,p,c);
    pushup(node);
}
inline void add(int x,int val){
    for(int i=x;i<=n;i+=i&-i) update(1,len,rt[i],a[x],val);
}
inline ll query(int l,int r,int k){
    if(l==r) return 1LL*k*lsh[l];
    ll v=0,v2=0;
    for(int i=1;i<=sum;i++) v-=t[t[tl[i]].rs].val,v2-=t[t[tl[i]].rs].sum;
    for(int i=1;i<=cnt;i++) v+=t[t[tr[i]].rs].val,v2+=t[t[tr[i]].rs].sum;
    if(v==k) return v2;
    int mid=l+r>>1;
    if(v>k){
      for(int i=1;i<=sum;i++) tl[i]=t[tl[i]].rs;
      for(int i=1;i<=cnt;i++) tr[i]=t[tr[i]].rs;
      return query(mid+1,r,k);
    }
    else{
      for(int i=1;i<=sum;i++) tl[i]=t[tl[i]].ls;
      for(int i=1;i<=cnt;i++) tr[i]=t[tr[i]].ls;
      return v2+query(l,mid,k-v);
    }
}
inline double solve(int l,int r,int k){
    sum=cnt=0;
    ll s=0;
    for(int i=l-1;i;i-=i&-i) tl[++sum]=rt[i],s-=t[rt[i]].sum;
    for(int i=r;i;i-=i&-i) tr[++cnt]=rt[i],s+=t[rt[i]].sum;
    ll t=query(1,len,k-1);
    return (double)(t+(double)(s-t)/(r-l-k+2))/k;
}
int main(){
    n=read();
    for(int i=1;i<=n;i++) a[i]=read(),lsh[++len]=a[i];
    m=read();
    for(int i=1;i<=m;i++){
        q[i].op=read(),q[i].x=read(),q[i].y=read();
        if(q[i].op==1) lsh[++len]=q[i].y;
        else q[i].k=read();
    }
    sort(lsh+1,lsh+1+len);
    len=unique(lsh+1,lsh+1+len)-lsh-1;
    for(int i=1;i<=n;i++)
        a[i]=lower_bound(lsh+1,lsh+1+len,a[i])-lsh,add(i,1);
    for(int i=1;i<=m;i++){
        if(q[i].op==1){
          add(q[i].x,-1);
          a[q[i].x]=lower_bound(lsh+1,lsh+1+len,q[i].y)-lsh;
          add(q[i].x,1);
        }
        else printf("%.3f\n",solve(q[i].x,q[i].y,q[i].k));
    }
    return 0;
}
```
::::
::::success[大肥鱼卡常 90pts Code（C语言）]
```c
#include <stdio.h>
#include <stdlib.h>

typedef long long ll;

static char buf[1 << 20], *p1 = buf, *p2 = buf;
static inline char gc() {
    if (p1 == p2) {
        p2 = (p1 = buf) + fread(buf, 1, 1 << 20, stdin);
        if (p1 == p2) return 0;
    }
    return *p1++;
}
static inline int read() {
    int x = 0;
    char c = gc();
    while (c < '0' || c > '9') c = gc();
    while (c >= '0' && c <= '9') {
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = gc();
    }
    return x;
}

#define N 200005
#define M 25000000 

int n, m, a[N], rt[N], tot, lsh[N << 1], len;
int P = 1, DEP = 0; 

int ls[M], rs[M], val[M];
ll sum[M];

struct Query {
    int op, x, y, k;
} q[N];

int tl[40], tr[40], sum_nodes, cnt_nodes;

static inline void update(register int i, register int pos, register int k) {
    register int u = rt[i];
    if (!u) u = rt[i] = ++tot;
    
    register int tl_pos = pos + P - 1;
    register ll vv = lsh[pos];
    
    for (register int dep = DEP - 1; dep >= 0; --dep) {
        val[u] += k;
        sum[u] += k * vv;
        
        if ((tl_pos >> dep) & 1) {
            if (!rs[u]) rs[u] = ++tot;
            u = rs[u];
        } else {
            if (!ls[u]) ls[u] = ++tot;
            u = ls[u];
        }
    }
    val[u] += k;
    sum[u] += k * vv;
}

static inline void add(register int x, register int pos, register int v) {
    for (register int i = x; i <= n; i += i & -i) {
        update(i, pos, v);
    }
}

static inline ll query(register int k) {
    register int L = 1;
    register ll ans = 0;
    
    for (register int dep = DEP - 1; dep >= 0; --dep) {
        register ll R_cnt = 0, R_sum = 0;
        
        for (register int i = 1; i <= sum_nodes; ++i) {
            register int u = rs[tl[i]];
            R_cnt -= val[u]; R_sum -= sum[u];
        }
        for (register int i = 1; i <= cnt_nodes; ++i) {
            register int u = rs[tr[i]];
            R_cnt += val[u]; R_sum += sum[u];
        }
        
        if (R_cnt >= k) {
            for (register int i = 1; i <= sum_nodes; ++i) tl[i] = rs[tl[i]];
            for (register int i = 1; i <= cnt_nodes; ++i) tr[i] = rs[tr[i]];
            L = L << 1 | 1;
        } else {
            ans += R_sum;
            k -= R_cnt;
            for (register int i = 1; i <= sum_nodes; ++i) tl[i] = ls[tl[i]];
            for (register int i = 1; i <= cnt_nodes; ++i) tr[i] = ls[tr[i]];
            L = L << 1;
        }
    }
    ans += 1LL * k * lsh[L - P + 1];
    return ans;
}

static inline double solve(register int l, register int r, register int k) {
    sum_nodes = cnt_nodes = 0;
    register ll s = 0;
    
    for (register int i = l - 1; i; i -= i & -i) {
        tl[++sum_nodes] = rt[i];
        s -= sum[rt[i]];
    }
    for (register int i = r; i; i -= i & -i) {
        tr[++cnt_nodes] = rt[i];
        s += sum[rt[i]];
    }
    
    if (k == 1) return (double)s / (r - l + 1);

    register ll t_val = query(k - 1);
    return (double)(t_val + (double)(s - t_val) / (r - l - k + 2)) / k;
}

int cmp(const void *a, const void *b) {
    int x = *(int*)a;
    int y = *(int*)b;
    return x < y ? -1 : (x > y ? 1 : 0);
}

int my_lower_bound(int arr[], int l, int r, int x) {
    int ans = r + 1;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (arr[mid] >= x) {
            ans = mid;
            r = mid - 1;
        } else {
            l = mid + 1;
        }
    }
    return ans;
}

int main() {
    n = read();
    for (register int i = 1; i <= n; ++i) {
        a[i] = read();
        lsh[++len] = a[i];
    }
    
    m = read();
    for (register int i = 1; i <= m; ++i) {
        q[i].op = read(); q[i].x = read(); q[i].y = read();
        if (q[i].op == 1) lsh[++len] = q[i].y;
        else q[i].k = read();
    }
    
    qsort(lsh + 1, len, sizeof(int), cmp);
    
    int new_len = 1;
    for (register int i = 2; i <= len; ++i) {
        if (lsh[i] != lsh[new_len]) {
            lsh[++new_len] = lsh[i];
        }
    }
    len = new_len;
    
    P = 1; DEP = 0;
    while (P <= len) P <<= 1, ++DEP;
    
    for (register int i = 1; i <= n; ++i) {
        a[i] = my_lower_bound(lsh, 1, len, a[i]);
        add(i, a[i], 1);
    }
    
    for (register int i = 1; i <= m; ++i) {
        if (q[i].op == 1) {
            add(q[i].x, a[q[i].x], -1);
            a[q[i].x] = my_lower_bound(lsh, 1, len, q[i].y);
            add(q[i].x, a[q[i].x], 1);
        } else {
            printf("%.3f\n", solve(q[i].x, q[i].y, q[i].k));
        }
    }
    return 0;
}
```
::::
