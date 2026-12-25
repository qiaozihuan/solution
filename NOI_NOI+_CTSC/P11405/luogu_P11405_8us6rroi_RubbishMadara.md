# 题目 P11405 题解
## 题目分析
对于题目有如下的转移方程：

$$f_i=\min_{j=i-k }^{i}( f_j+\max_{ l=j+1 }^{i} s_l)$$ 

其实对于 $j$ 这个决策点有用的不多，考虑 $j$， $j$ 要么 $j=i-k$，要么 $s_{j-1}$ 是 $j-1\sim i$ 的严格最大值。

我们假设 $s_j$ 不是严格最大值，并且 $j$ 为决策点，则有：

因为 $f_i$ 一定是单调不减，又因为 $s_j$ 不是严格最大值，所以 $$\max_{k=j+1}^{i} s_k=\max_{k=j}^{i}s_k$$。

则 $$f_{j-1}+\max_{k=j}^{i}s_k=f_{j-1}+\max_{k=j+1}^{i}s_k$$，由于 $f_{j-1}\le f_j$。

所以 $f_j+\max_{k=j+1}^{i}s_k\ge f_j-1+\max_{k=j+1}^{i}s_k$。

所以只有 $s_j$ 是 $\max_{k=j}^{i}s_k$ 的严格最大值，否则$j-1$更优，而当 $j=i-k$，$j-1$ 都不存在转移式里，然后对于转移式。
## 思路
我们能想到对于 $\max_{ l=j+1 }^{i} s_l$ 可以用一个双端队列维护，而对于标砖决策点和非标准决策点用一个单调栈和单调队列维护。

而对于我们的 $f_i$ 的转移有 $3$ 个可选：
1. 候选一：边界决策点，含义：对应转移方程中的 $j = i-k$。为什么是 $l-1$：$q$ 是维护区间最大值的单调队列，$l$是当前合法范围的最左端指针。当 $l$ 指向第一个合法位置时， $l-1$ 恰好对应了刚好跨越 $k$ 个甲虫的边界位置。这个点是强制保留的，因为它的 $j−1$ 不在合法范围内。
3. 候选二：非标准决策点队列的队首，含义：所有不满足"严格最大值"条件、但在合法范围内的决策点。为什么是队首  $p_L$：$p$ 是一个单调队列，在入队时通过```while(val(p[R]) > val(r))```保证了队列中元素的  $val$ 值是单调递增的。因此，队首  $p_L$  一定是这个集合中代价最小的。
4. 候选三：标准决策点栈的栈顶含义：所有满足$s_j$是区间 $j\sim i$ 严格最大值的决策点。为什么是栈顶  $g_{top}$：$g$ 是一个单调栈，在入栈时通过 ```if(val(g[top]) > val(r)) ```保证了栈中元素的    $val $ 值是单调递增的（栈顶最小）。因此，栈顶 $ g_{top} $ 一定是这个集合中代价最小的。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int M=2.5e6+5;
const int mod=1e9+7;
int lt[M],rt[M],I,f;
long long ans[M];
//左边第一个大于他的下标和右边第一个大于他的下标
int g[M],l=1,r,q[M],L=1,R,p[M],top;
int solve(int n,int k,int s[]){
    #define val(i) (ans[max(lt[q[i]],I-k)]+s[q[i]])
    for(int i=n;i>=1;i--){
        s[i]=s[i-1];
        //便于处理边界
    }
    for(int i=n;i>=1;--i){
		while(top&&s[g[top]]<s[i]){
            lt[g[top--]]=i;
        }
		rt[i]=g[top];
		g[++top]=i;
	}
    top=0;
    for(int i=1;i<=n;i++){
        I=i;
        while(l<=r&&s[q[r]]<=s[i]){
            r--;
        }
        q[++r]=i;
        while(l<=r&&i-k>=lt[q[l]]){
            //现在的点是i,则拍死k只，的起点就是i-k+1,i-k+1>j(决策点),i-k>=j
            l++;
        }
        while(top&&g[top]>=r){
            top--;
        }
        if(rt[i]&&rt[i]<=lt[i]+k){
            //作为标准决策点加入
            if(!top||val(g[top])>val(r)){
                g[++top]=r;
            }
        }
        else{
            //作为非标准决策点加入
            while(L<=R&&val(p[R])>val(r)){
                R--;
            }
            p[++R]=r;
        }
        while(L<=R&&p[L]<l){
            L++;
        }
        ans[i]=1ll<<60;
        if(l>1){
            ans[i]=val(l-1);
        }
        if(L<=R){
            ans[i]=min(ans[i],val(p[L]));
        }
        if(top){
            ans[i]=min(ans[i],val(g[top]));
        }
    }
    for(int i=n,w=1;i>=1;i--,w=w*23ll%mod){
        f=(1ll*f+ans[i]%mod*w%mod)%mod;
    }
    return f;
}
```
