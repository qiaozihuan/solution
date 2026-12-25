## 前言

这题有点难想，但代码不长。

## 解题思路

考虑暴力 DP。设 $dp_{i,j}$ 表示前 $i$ 个景点分成 $j$ 天游览的最大评分，整体时间复杂度为 $\Theta(n\times k)$。

$$dp_{i,j}=\max\limits_{l=i-k}^{i-1}(dp_{l,j-1}+\max\limits_{x=l+1}^{i}{a_x})$$

此时，我们配合特殊性质可以拿到 $40$ 分，显然不优，需要优化。由于有 $t$ 的限制，我们可以改变一下 DP 的设计。重设 $dp_{i,j}$ 表示前 $i$ 个景点用最短的天数，那么转移方程就得改一下，可以想到给每一天减去一个 $\infty$，这里的 $\infty$ 表示一个极大值，这样最大值一定在最少天数上取到，最后计算答案再加上 $\left\lceil\dfrac{n}{k}\right\rceil\times \infty$ 即可。此时式子是这样的：

$$dp_i=\max\limits_{l=i-k}^{i-1}(dp_l+\max\limits_{x=l+1}^{i}{a_x})-\infty$$

这样只优化了空间，时间复杂度还是 $\Theta(n\times k)$，考虑继续优化。由于是求区间最大值，我们考虑使用线段树来维护，但是 $dp_l+\max\limits_{x=l+1}^{i}{a_x}$ 会变化，所以我们还得再考虑一下加入 $i$ 这个景点有什么影响，若 $j<i$ 并且 $\max\limits_{x=j+1}^{i-1}{a_x}<a_i$，那么就会产生影响，增值为 $a_i-\max\limits_{x=j+1}^{i-1}{a_x}$，如何快速求出这个 $j$ 呢？考虑单调栈，每次取出小于等于 $a_i$ 的栈顶元素，更新并弹出，由于每个景点只会入栈一次出栈一次，时间复杂度是 $\Theta(n)$ 的，没有影响。至此，我们在 $\Theta(n\log n)$ 的时间复杂度下通过了此题。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define INF 10000000000000

int n,k,a[1000010],dp[1000010],s[1000010],top;
struct node{
    int sum,tag;
}tree[4000010];
inline void pushup(register int cur){
    tree[cur].sum=max(tree[cur<<1].sum,tree[cur<<1|1].sum);
}
inline void addtag(register int cur,register int val){
    tree[cur].tag+=val;
    tree[cur].sum+=val;
}
inline void pushdown(register int cur){
    if(!tree[cur].tag)return ;
    addtag(cur<<1,tree[cur].tag);
    addtag(cur<<1|1,tree[cur].tag);
    tree[cur].tag=0;
}
inline void update(register int cur,register int l,register int r,register int x,register int y,register int z){
    if(l>y||r<x)return ;
    if(x<=l&&r<=y){
        addtag(cur,z);
        return ;
    }
    register int mid=l+r>>1;
    pushdown(cur);
    update(cur<<1,l,mid,x,y,z),update(cur<<1|1,mid+1,r,x,y,z);
    pushup(cur);
}
inline int query(register int cur,register int l,register int r,register int x,register int y){
    if(l>y||r<x)return LLONG_MIN;
    if(x<=l&&r<=y)return tree[cur].sum;
    register int mid=l+r>>1;
    pushdown(cur);
    return max(query(cur<<1,l,mid,x,y),query(cur<<1|1,mid+1,r,x,y));
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>k;
    for(register int i=1;i<=n;i++)cin>>a[i];
    for(register int i=1;i<=n;i++){
        while(top&&a[s[top]]<a[i]){
            update(1,0,n,s[top-1],s[top]-1,a[i]-a[s[top]]);
            top--;
        }
        while(top&&a[s[top]]==a[i])top--;
        s[++top]=i;
        update(1,0,n,i-1,i-1,dp[i-1]+a[i]);
        dp[i]=query(1,0,n,max(0ll,i-k),i-1)-INF;
    }
    cout<<dp[n]+(int)ceil(n*1.0/k)*INF;
    return 0;
}
```
