## 前言
此题跟 [P1484 种树](https://www.luogu.com.cn/problem/P1484) 几乎一样，你可以先把种树过了再来看此篇题解。
## 题目大意
现在有 $N$ 颗可以吃的糖 ，每颗糖都有一个美味值 $A_i$，且不能吃两颗相邻的糖果，求对于每个 $j (1 \le j \le \frac{N}{2})$，吃掉 $j$ 个糖果可以获得的最大美味值总和是多少。
##  思路分析
### 1. 为什么不能直接贪心？
如果每次都选当前最大的糖果，可能会错过更优解。
例如：$3, 5, 1, 7, 6$

直接贪心：先选 $7$，然后只能选 $5$，总和 $12$。

实际最优：选 $3, 1, 6$ 总和 $10$（当 $j=3$ 时）。

### 2. 反悔贪心思想
我们可以这样想：先选一个糖果，如果以后发现选它旁边的两个糖果更好，就反悔。
反悔的方法：把当前糖果的美味值改成 $左边+右边-当前$，这样以后选这个新值，就相当于反悔了之前的决定。

### 3. 双向链表
用 $l[i]$ 和 $r[i]$ 记录每个糖果左右两边还没被删的邻居。
选了一个糖果 $i$ 后，它的左右邻居就不能再选了，要删掉。

### 4. 优先队列
用大根堆存所有糖果（包括新合成的），每次取最大的。

### 5. 算法步骤

循环 $j=1$ 到 $\lceil \frac{N}{2} \rceil$，
然后每次取堆顶最大的糖果 $i$，用答案加上这个糖果的美味值并输出，并把 $a[i]$ 更新为 $a[l[i]]+a[r[i]]-a[i]$，最后删掉 $l[i]$ 和 $r[i]$，且把新值放回堆。
## AC Code
``` cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int a[500005],l[500005],r[500005],vis[500005],n,k,ans;
struct node{
    int val,id;
    bool operator<(const node x)const{
        return val<x.val;
    }
};
priority_queue<node> q;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n;
    k=(n+1)/2;
    a[0]=a[n+1]=-1e18;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        q.push({a[i],i});
        l[i]=i-1;
        r[i]=i+1;
    }
    r[n]=n+1;
    l[1]=0;
    for(int j=1;j<=k;j++){
        while(vis[q.top().id]) q.pop();
        node now=q.top();
        q.pop();
        int id=now.id;
        ans+=now.val;
        int ll=l[id],rr=r[id];
        a[id]=a[ll]+a[rr]-a[id];
        r[l[ll]]=r[ll];
        l[r[ll]]=l[ll];
        vis[ll]=1;
        r[l[rr]]=r[rr];
        l[r[rr]]=l[rr];
        vis[rr]=1;
        q.push({a[id],id});
        cout<<ans<<'\n';
    }
}
```
