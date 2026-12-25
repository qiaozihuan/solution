### 题意：
题目说给定一个长度为 $n$ 的序列 $a$，定义一次操作为选择一个序列中的数将它乘 $2$，一个序列的权值为最少将序列变成单调不降的操作数。

### 题目分析：
首先我们可以想到当序列降序时，我们记录当前需要操作几次才能大于等于前面的数，那么前面的数操作了多少次，当前数就还要多操作多少次，不难发现这是个前缀和。但这样我们无法处理当前值本身就大于等于前面一个数的情况，因为前面的数操作了以后可能还是小于当前数，我们就不用操作。我们考虑求前面的数最多操作多少次还能小于等于当前数，我们将这个次数的负值记录为当前权值，在前缀和即可。

我们以为我们会了在线做法，然后提交就发现错飞了。我们忽略了一个潜在条件，操作不可能为负数次，我们在前缀和时和 $0$ 取最大值即可，那么我们现在可以推出答案的式子，定义 $num$ 表示前文所说的权值，$a$ 为每个位置的贡献。设 $b_i=num_i$，$a_{l-1}=0$，且对 $l\le i\le r$ 有 $a_i=\max(0,a_{i-1}+b_i)$，则答案为 $\sum_{i=l}^r a_i$。

我们不难发现第 $i$ 个位置的贡献式子就是以第 $i$ 个位置结尾的最大子段和，定义 $num$ 的前缀和为 $sum$，那么可以转化：
$$a_i=sum_i-\min_{k=l}^i{sum_k}$$
我们将 $a$ 合并一下，最终答案即为：
$$\sum_{i=l}^r{sum_i}-\sum_{i=l}^r{\min_{k=l}^i{sum_k}}$$
前面我们可以直接前缀和，后面我们可以离线下来，先单调栈求出贡献区间，扫描线线段树算答案即可。

### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define lc p<<1
#define rc p<<1|1
const int N=3e5+10;
const ll INF=1e18;
inline int read(){
    int w=0,f=1;
    char ch=getchar();
    while(ch<'0' || '9'<ch){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while('0'<=ch && ch<='9'){
        w=(w<<3)+(w<<1)+(ch^48);
        ch=getchar();
    }
    return w*f;
}
inline void write(ll x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>=10) write(x/10);
    putchar(x%10+'0');
}
int n,q,x[N],num[N],l,r,nxt[N];
ll ans[N],sum[N],sum1[N];
vector<pair<int,int>> g[N];
stack<int> stk;
struct node{
    int l,r;
    ll sum,add;
}tree[N*4];
inline void push_up(int p){
    tree[p].sum=tree[lc].sum+tree[rc].sum;
}
inline void build(int p,int l,int r){
    tree[p]={l,r,0,-INF};
    if(l==r) return;
    int mid=(l+r)>>1;
    build(lc,l,mid);
    build(rc,mid+1,r);
    push_up(p);
}
inline void push_down(int p){
    if(tree[p].add!=-INF){
        tree[lc].add=tree[p].add;
        tree[rc].add=tree[p].add;
        tree[lc].sum=(tree[lc].r-tree[lc].l+1)*tree[p].add;
        tree[rc].sum=(tree[rc].r-tree[rc].l+1)*tree[p].add;
        tree[p].add=-INF;
    }
}
inline void update(int p,int l,int r,ll k){
    if(l<=tree[p].l && tree[p].r<=r){
        tree[p].sum=(tree[p].r-tree[p].l+1)*k;
        tree[p].add=k;
        return;
    }
    push_down(p);
    if(tree[lc].r>=l) update(lc,l,r,k);
    if(tree[rc].l<=r) update(rc,l,r,k);
    push_up(p);
}
inline ll query(int p,int l,int r){
    if(l<=tree[p].l && tree[p].r<=r) return tree[p].sum;
    push_down(p);
    ll sum=0;
    if(tree[lc].r>=l) sum+=query(lc,l,r);
    if(tree[rc].l<=r) sum+=query(rc,l,r);
    return sum;
}
signed main(){
    cin.tie(0);cout.tie(0);
    n=read();q=read();
    for(int i=1;i<=n;i++){
        x[i]=read();
        if(i==1) continue;
        if(x[i]>x[i-1]){
            ll now=x[i-1];
            while(now*2<=x[i]){
                now*=2;
                num[i]--;
            }
        }else{
            ll now=x[i];
            while(now<x[i-1]){
                now*=2;
                num[i]++;
            }
        }
        sum[i]=sum[i-1]+num[i];
        sum1[i]=sum1[i-1]+sum[i];
    } 
    for(int i=1;i<=q;i++){
        l=read(),r=read();
        g[l].push_back({r,i});
        ans[i]+=sum1[r]-sum1[l];
    } 
    for(int i=n;i>=1;i--){
        while(!stk.empty() && sum[stk.top()]>=sum[i]) stk.pop();
        if(stk.empty()) nxt[i]=n+1;
        else nxt[i]=stk.top();
        stk.push(i);
    }
    build(1,1,n);
    for(int i=n;i>=1;i--){
        update(1,i,nxt[i]-1,sum[i]);
        for(auto now:g[i]){
            if(i+1<=now.first) ans[now.second]-=query(1,i+1,now.first);
        }
    }
    for(int i=1;i<=q;i++){
        write(ans[i]);
        putchar('\n');
    }
    return 0;
}
```
