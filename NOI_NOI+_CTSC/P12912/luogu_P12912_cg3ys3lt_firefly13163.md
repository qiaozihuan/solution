## 题解

模拟赛做到的，场上写的是倒着做的做法，先打了个 $n^2$ 验证思路，注意到题解没有解释倒着做的最优子结构的性质，遂证明一下。

若经历若干轮删除的序列是 $w$，则可以删除的位置 $i$ 满足 $w_i>\sum_{j>i}w_j$，即该位置大于 $i$ 的剩下数的后缀和。

这是直观的，后缀和表示仍然要选取的数，若选取到该位置 $i$ 时承重 $W=\sum _{j>i}w_j\ge w_i$，则必然将 $W$ 减去 $w_i$，此时不能保证剩下的数都选上。

那么我们会贪心地选择当前可删位置中最大、最靠后的，以保证答案最大的同时尽可能地扩充可删集合。

若是正着做，这是不好刻画的，因此可能需要 dp 维护最优子结构，但是这其实具有可以贪心的性质。

这样为什么是正确的，下面给出简单的证明。

若当前这一步删除了位置 $i$，并且在下一步重新选择了 $i$，而删去了位置 $j,k$，我们对下一步选取删除的位置 $j,k$ 进行一个简单的讨论。

设删除位置 $i$ 前的可删位置集合为 $S$，删除后新增的可删除的位置集合为 $S'$。

若 $j,k\in S$，则 $w_j,w_k\le w_i$，不可能更优。

因此 $j,k$ 中至少要选取一个非 $S$ 中的位置，且不可能都属于 $S'$，因为在原序列较后的位置必然不满足条件，因此假定 $j\in S$，那么明确此时删去 $w_j$ 可扩充的 $S'$ 必然包含于 $w_i$ 的 $S'$，其权值小于等于 $w_i$，位置前于 $i$，同样不优，得证。

那么维护一下可删位置的集合，每个位置只存在一次状态的转变，复杂度均摊正确，用线段树实现，复杂度是 $O(n\log n)$。

还有就是安利一下一类势能分析题目线段树的实现方法，不要在修改过程时改变位置状态，单独提出来，可能常数更大，但不容易错（详见 code 中的 renew 函数）。

## code

```cpp
/*

01010101  01010  10101	 010101  01010101  0      1	    1
1           1	 0    0  1		 1		   1       0   0
01010101	0	 10101	 010101  01010101  0	    1 1
1			1	 01		 1		 1         1 	     0	
0		  	0	 1 01	 0		 0         0	     1
1		  10101  0  0101 101010  1         1010101   0

*/

#include <iostream>
#include <cstring>
#include <cstdio>
#include <algorithm>
#include <vector>
#define ls(x) x<<1
#define rs(x) x<<1|1
#define minn(x) tr[x].minn
#define tag(x) tr[x].tag
#define maxn(x) tr[x].maxn
#define int long long

using namespace std;

const int N=5e5+10,inf=1e15;

int n;
int a[N],s[N],now;
vector<int> ans;

struct node{
    int minn,tag;
    pair<int,int> maxn;
    node(){
        minn=inf;
        tag=0;
        maxn={0,0};
    }
};
node tr[N<<2];

inline void addtag(int p,int k){
    minn(p)+=k;
    tag(p)+=k;
}

inline void pushup(int p){
    minn(p)=min(minn(ls(p)),minn(rs(p)));
    maxn(p)=max(maxn(ls(p)),maxn(rs(p)));
}

inline void pushdown(int p){
    if(tag(p)!=0){
        addtag(ls(p),tag(p));
        addtag(rs(p),tag(p));
        tag(p)=0;
    }
}

inline void build(int p,int pl,int pr){
    if(pl==pr){
        minn(p)=s[n]-s[pl]-a[pl];
        return;
    }
    int mid=pl+pr>>1;
    build(ls(p),pl,mid);
    build(rs(p),mid+1,pr);
    pushup(p);
}

inline void renew(int p,int pl,int pr){
    if(minn(p)>=0){
        return;
    }
    if(pl==pr){
        if(minn(p)<0){
            maxn(p)={a[pl],pl};
        }
        return;
    }
    pushdown(p);
    int mid=pl+pr>>1;
    renew(ls(p),pl,mid);
    renew(rs(p),mid+1,pr);
    pushup(p);
}

inline void update(int p,int pl,int pr,int l,int r,int k){
    if(l>r){
        return;
    }
    if(l<=pl&&r>=pr){
        addtag(p,k);
        return;
    }
    pushdown(p);
    int mid=pl+pr>>1;
    if(l<=mid){
        update(ls(p),pl,mid,l,r,k);
    }
    if(r>mid){
        update(rs(p),mid+1,pr,l,r,k);
    }
    pushup(p);
}

inline void del(int p,int pl,int pr,int pos){
    if(pl==pr){
        minn(p)=inf;
        maxn(p)={-inf,-inf};
        update(1,1,n,1,pl-1,-a[pl]);
        renew(1,1,n);
        return;
    }
    pushdown(p);
    int mid=pl+pr>>1;
    if(pos<=mid){
        del(ls(p),pl,mid,pos);
    }
    if(pos>mid){
        del(rs(p),mid+1,pr,pos);
    }
    pushup(p);
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for(int i(1);i<=n;++i){
        cin>>a[i];
        s[i]=s[i-1]+a[i];
    }
    now=s[n];
    ans.push_back(now);
    build(1,1,n);
    renew(1,1,n);
    for(int i(1);i<n;++i){
        pair<int,int> temp=maxn(1);
        now-=temp.first;
        del(1,1,n,temp.second);
        ans.push_back(now);
    }
    for(int i(ans.size()-1);i>=0;--i){
        cout<<ans[i]<<' ';
    }
    return 0;
}
```
