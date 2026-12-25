💤

注意到是异或，所以只考虑 $\texttt{mex}$ 的奇偶性。

枚举 $x$ 从 $0$ 到 $n$，此时我们对于每一个 $i\in [1,n]$ 维护一个 $L_i(x)$，表示 $L_i(x) \sim i$ 包含了 $0 \sim x$。

加入我们当前要处理的是 $x$，也就是寻找有多少个区间的 $\texttt{mex}=x$，那么实际上就是统计 $f(x)=\sum L_i(x-1)-lst_i(x)$。

其中 $lst(i)$ 表示 $i$ 以及 $i$ 之前 $x$ 出现的最靠后的位置。初始每个 $L(i)=i$。

考虑我们只需要维护 $L$ 和 $lst$ 两个函数，注意到这两个函数都是单调不降的，考虑有哪些性质。

考虑这样一个事情，如下：

```_ _ _ 0 _ _ _ _ 0 _ _ 0 _ _```

然后填入 $1$ 后变成：

```_ 1 _ 0 _ 1 _ 1 0 _ 1 0 _ 1```

这些变化的位置会对整个序列产生哪些贡献呢？

首先会对 $1$ 两两之间的 $lst$ 产生一个影响，这个是好处理的。

$L_i(x)=\min(L_i(x-1),lst_i(x))$。

这个也是好理解的。

直接维护这俩东西，吉司机线段树维护一下。

怎么维护呢？胡了一个奇技淫巧。

考虑这样一个式子：

$$L_i(x-1)-L_i(x)=L_i(x-1)-\min(L_i(x-1),lst_i(x)) \\
= \max (0,L_i(x-1)-lst_i(x))$$

也就是 $f(x)=\sum L_i(x-1)-L_i(x)$。

这个就可以维护了吧，如果你比较闲，可以再差分维护一下统计答案。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

int n;
vector<int> pos[1000005];

struct node{
	int maxn;
	int mexx;
	int cnt;
	int sum;
}tree[4000005];
int ans;
inline void update(int p){
	tree[p].sum=tree[p<<1].sum^tree[p<<1|1].sum;
    if (tree[p<<1].maxn==tree[p<<1|1].maxn){
    	tree[p].maxn=tree[p<<1].maxn;
    	tree[p].cnt=tree[p<<1].cnt+tree[p<<1|1].cnt;
    	tree[p].mexx=max(tree[p<<1].mexx,tree[p<<1|1].mexx);
    }
	else if (tree[p<<1].maxn>tree[p<<1|1].maxn){
		tree[p].maxn=tree[p<<1].maxn;
		tree[p].mexx=max(tree[p<<1].mexx,tree[p<<1|1].maxn);
		tree[p].cnt=tree[p<<1].cnt;
	}
	else{
		tree[p].maxn=tree[p<<1|1].maxn;
		tree[p].cnt=tree[p<<1|1].cnt;
		tree[p].mexx=max(tree[p<<1].maxn,tree[p<<1|1].mexx);
    }
    return;
}

inline void build(int p,int l,int r){
    if (l==r){
    	tree[p].maxn=l;
    	tree[p].mexx=-1;
    	tree[p].cnt=1;
    	tree[p].sum=l&1;
    	return;
    }
    int mid=(l+r)/2;
    build(p<<1,l,mid);
    build(p<<1|1,mid+1,r);
    update(p);
    return;
}

inline void lazy(int p){
	if (tree[p<<1].maxn>tree[p].maxn){
		tree[p<<1].sum^=(tree[p<<1].cnt&1&((tree[p<<1].maxn-tree[p].maxn)&1));
		tree[p<<1].maxn=tree[p].maxn;
	}
	if (tree[p<<1|1].maxn>tree[p].maxn){
        tree[p<<1|1].sum^=(tree[p<<1|1].cnt&1&((tree[p<<1|1].maxn-tree[p].maxn)&1));
        tree[p<<1|1].maxn=tree[p].maxn;
    }
    return;
}

inline void change(int p,int l,int r,int L,int R,int val){
    if (L<=l && r<=R){
        if (val>=tree[p].maxn){
        	return;
		}
        if (val>tree[p].mexx){ 
            tree[p].sum^=(tree[p].cnt&1&((tree[p].maxn-val)&1));
            tree[p].maxn=val;
            return;
        }
    }
    lazy(p);
    int mid=(l+r)/2;
    if (L<=mid){
    	change(p<<1,l,mid,L,R,val);
	}
    if (mid<R){
    	change(p<<1|1,mid+1,r,L,R,val);
	}
    update(p);
    return;
}

signed main(){
	cin>>n;
    for (int i=1;i<=n;i++){
        int x;
        cin>>x;
        pos[x].push_back(i);
    }
    build(1,1,n);

    for (int x=0;x<=n+1;x++){
        if (!pos[x].size()){
            break;
        }

        int len=pos[x].size();
        if (pos[x][0]>1){
            change(1,1,n,1,pos[x][0]-1,0);
        }
        for (int i=0;i<len-1;i++){
            int L=pos[x][i];
            int R=pos[x][i+1]-1;
            change(1,1,n,L,R,pos[x][i]);
        }
        change(1,1,n,pos[x][len-1],n,pos[x][len-1]);
        if (tree[1].sum==1){
            ans^=(x^(x+1));
        }
    }
	cout<<ans;
    return 0;
}
```
