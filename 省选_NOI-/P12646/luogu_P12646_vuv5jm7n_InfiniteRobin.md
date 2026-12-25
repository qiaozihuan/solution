**该题弱化版见 [P12642](https://www.luogu.com.cn/problem/P12642)**。

本题解**不会**对弱化版的部分进行过多说明。

---

## 分析

因为我们每次能对序列中的每一个数乘 $2$，那么我们不妨把每一个数记为 $A_i \times 2^{k_i}$ 的形式，那么弱化版的答案就是 $\sum_{i=1}^n k_i$。具体求解 $k_i$ 的方法在此不说明。

在本题中，我们需要对原序列的子序列进行求解，最简单的思路当然是和弱化版一样，一一遍历求解，但显然太慢。

我们可以先把原序列变为升序，求出 $k_i$。

那么若是我们只需要将一部分排成升序呢？我们可以先把这一部分的 $k_i$ 取出观察，例如样例一的第一个询问，我们取出 $k_3 \sim k_9$：

$$1,3,4,2,3,4,4。$$

由于我们截取后，$A_3$ 变成了序列第一个数，因此显然 $k_3$ 应该为 $0$，也就是 $A_3$ 不用乘。竟然 $A_3$ 少乘了一次，那么之后的所有数都可以少乘一次，所以答案就是：

$$- 7 + \sum_{i=3}^9 k_i = 14。$$

总结一下，若是截取区间 $[l,r]$，$A_l$ 可以少乘 $k_l$ 次，记少乘的次数 $\Delta k_l = k_l$。那么对于 $l < i \le r$，$A_{i-1}$ 可以少乘 $\Delta k_{i-1}$ 次，所以 $A_i$ 最多可以少乘 $\Delta k_{i-1}$ 次，也就是：

$$\Delta k_i = \min\{k_i,\Delta k_{i-1}\}。$$

那么接下来我们掏出**线段树**求解。

我们用线段树维护区间内 $k$ 的最小值。假设现在求解区间 $[l,r]$。用线段树找到区间 $[l,r]$ 中第一个小于 $k_l$ 的数的位置，记为 $p$。

由 $\Delta k_i$ 的计算方法知：
$$\Delta k_l = \Delta k_{l+1} = \cdots = \Delta k_{p-1} = k_l。$$

那么 $[l,p-1]$ 这个区间的答案就是：
$$\sum_{i=l}^{p-1} k_i - k_l \times (p-l)。$$

求和部分前缀和预处理一下即可。

最后，我们让 $p \to l$ 继续缩小区间求解即可。

---

## Code

上代码！

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 3e5;
#define lson 2*k
#define rson 2*k+1
typedef long long ll;
ll n,x,q;
ll pw[N]; //每个数乘 2 的次数，就是文中的 k
ll a[N],pre[N]; //前缀和

struct SegmentTree{ //线段树维护最小值
    struct node{
        ll l,r,minn;
    }tree[4*N];

    void build(ll l,ll r,ll k){
        tree[k].l = l; tree[k].r = r;
        if(l==r){
            tree[k].minn = pw[l];
            return;
        }
	    build(l,(l+r)/2,lson); //建立左子树 
	    build((l+r)/2+1,r,rson); //建立右子树 
	    tree[k].minn = min(tree[lson].minn , tree[rson].minn); //求该节点的值 
    }

    ll query(ll k,ll l,ll r,ll val){
        if(tree[k].r < l || tree[k].l > r) return -1;
        if(tree[k].l == tree[k].r){
            if(tree[k].minn < val) return tree[k].l;
            else return -1;
        }
        ll mid = (tree[k].l + tree[k].r) >> 1;
        if(l <= tree[k].l && tree[k].r <= r){
            if(tree[k].minn >= val) return -1;
            if(tree[lson].minn < val) return query(lson,l,r,val);
            else return query(rson,l,r,val);
        }
        ll res = query(lson,l,r,val);
        if(res!=-1) return res;
        return query(rson,l,r,val);
    }
}SegT;

void init(){ //初始化
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        cin>>a[i];
    }
    
    for(int i=2;i<=n;i++){ //同弱化版的求解方法
        ll res=0;
        ll minn = min(a[i-1],a[i]);
        ll maxn = max(a[i-1],a[i]);
        while(minn<maxn){
            minn*=2;
            res++;
        } 
        if(maxn == a[i]){
            if(maxn == minn) res++;
            pw[i] = pw[i-1] - res + 1;
            pw[i] = max(pw[i],1ll*0);
            pre[i] = pre[i-1] + pw[i];
        }
        else{
            pw[i] = pw[i-1] + res;
            pre[i] = pre[i-1] + pw[i];
        }
    }
}

ll solve(ll l,ll r){ //求解
    ll ans=0;
    //记录[l,r]里第一个小于 pw[l] 的数的位置
    int find = SegT.query(1,l,r,pw[l]);
    if(find == -1){ //如果没找到
        ans = pre[r] - pre[l-1] - pw[l] * (r-l+1); //直接求出来
    }
    else{ //否则先求一部分
        ans = pre[find - 1] - pre[l-1] - pw[l] * (find - l);
        ans += solve(find,r); //然后缩小区间继续求解
    }
    return ans;
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    
    init(); //初始化
    SegT.build(1,n,1); //建树

    ll l,r;
    while(q--){
        cin>>l>>r;
        cout<<solve(l,r)<<"\n";
    }
    return 0;
}
```

这个做法单个测试点最大时间 $500$ 毫秒，虽然说构造出 $k$ 递减的数据可以将其卡掉，但是在 $A_i \le 10^9$ 的数据范围下应该构造不出来。

---

## 彩蛋之我是奶龙

注意到前文要求**区间 $[l,r]$ 中第一个小于 $k_l$ 的数的位置**。就在我写完这篇题解后发现了**单调栈的模板题**，所以我们为什么不用单调栈！

单调栈模板见 [P5788](https://www.luogu.com.cn/problem/P5788)。

所以，换成单调栈之后代码如下，比线段树少了不少。而且时间也从 $2s$ 降至 $0.4s$。所以，我是奶龙。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 3e5;
#define lson 2*k
#define rson 2*k+1
typedef long long ll;
ll n,x,q;
ll pw[N]; //每个数乘 2 的次数，就是文中的 k
ll a[N],pre[N]; //前缀和
stack <ll> s;
int pos[N];

void init(){ //初始化
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        cin>>a[i];
    }
    
    for(int i=2;i<=n;i++){ //同弱化版的求解方法
        ll res=0;
        ll minn = min(a[i-1],a[i]);
        ll maxn = max(a[i-1],a[i]);
        while(minn<maxn){
            minn*=2;
            res++;
        } 
        if(maxn == a[i]){
            if(maxn == minn) res++;
            pw[i] = pw[i-1] - res + 1;
            pw[i] = max(pw[i],1ll*0);
            pre[i] = pre[i-1] + pw[i];
        }
        else{
            pw[i] = pw[i-1] + res;
            pre[i] = pre[i-1] + pw[i];
        }
    }
    for(int i=n;i>=1;i--){
        while(!s.empty() && pw[s.top()] >= pw[i]) s.pop();
        pos[i] = (s.empty() ? -1 : s.top());
        s.push(i);
    }
}

ll solve(ll l,ll r){ //求解
    if(l>r) return 0;
    ll ans=0;
    //记录[l,r]里第一个小于 pw[l] 的数的位置
    
    int find = min(1ll*pos[l],r+1);
    //cout<<pos[l]<<" ";
    if(find == -1){ //如果没找到
        ans = pre[r] - pre[l-1] - pw[l] * (r-l+1); //直接求出来
    }
    else{ //否则先求一部分
        ans = pre[find - 1] - pre[l-1] - pw[l] * (find - l);
        ans += solve(find,r); //然后缩小区间继续求解
    }
    return ans;
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    
    init(); //初始化

    ll l,r;
    while(q--){
        cin>>l>>r;
        cout<<solve(l,r)<<"\n";
    }
    return 0;
}

//我是奶龙！！！
```
