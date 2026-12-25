# P8180 「EZEC-11」Unmemorable
抽象做法。

## Description

你有一个长度为 $n$ 的排列 $a$。

其中对于每一个位置 $i$，记录两个值 $l_i$，$r_i$。

$l_i$ 表示位置 $i$ 左边的最大的 $x$。其中 $x$ 满足 $a_x<a_i$。

$r_i$ 表示位置 $i$ 右边的最小的 $x$。其中 $x$ 满足 $a_x<a_i$。

现在把序列 $l$ 和序列 $r$ 分别重新排列，求有多少个可能的原序列。

答案对 $998244353$ 取模。

保证至少有一个原序列，换句话说，你不用考虑无解。

## Solution

首先你写一个指数级暴力。然后把所有的排列的 $l$ 数组和 $r$ 数组写出来。

发现，好像每一个排列的 $l$ 和 $r$ 在排序之后也不会相同。

就是说，如果要唯一决定 $l$ 和 $r$，并不需要知道 $l_i$ 和 $r_i$，而是知道数码出现的数量就够了。

证明在别的题解里面有。

---

现在考虑如何还原。

对于 $l$ 数组，如果 $x$ 出现了，那么 $l_{x+1}$ 必定等于 $x$。

> 证明：
>
> 考虑 $a_x$ 和 $a_{x+1}$ 的关系。因为 $a$ 是排列，所以不存在相等的情况。
>
> 如果 $a_x<a_{x+1}$，那么 $l_{x+1}=x$，结论成立。
>
> 如果 $a_x>a_{x+1}$，那么对于所有 $j\in [x+1,n]$，其 $l_j$ 不可能等于 $x$。
>
> 若 $l_j=x$，根据定义，$a_j>a_x$，$a_j<a_{x+1}$，与条件矛盾。
>
> 证毕。

所以每一个数码都可以对应回原来的位置。

考虑多余的数码在那里放置。考虑一个 $l_i$ 数组：`0,0,1,1,1,1,3`。

定义 $l_i$ 当前没有数，此时 $l_i=-1$。

此时根据第一步，还原出数组：`0,1,-1,3,-1,-1,-1`。

直接上结论：从后往前维护所有 $l_i=-1$ 的 $i$，遇到一个 $l_i\ne-1$ 的值，如果 $l_i$ 这个数码没有填完，就直接从栈里弹出若干个位置，直到当前数码填完。

证明从单调栈和大小关系很容易得出，不证明。~~留给读者自证。~~

$r_i$ 的重排类似，不在赘述。

---

你现在得到了原来的 $a$ 数组的 $l_i$ 和 $r_i$。你需要计算 $a$ 的可能的数量。

考虑递归的计算。即当前考虑到区间 $[L,R]$，此时的方案数。

首先，找到当前区间的最小值。

一个点 $i$ 是区间的最小值当且仅当 $l_i<L$ 且 $r_i>R$。

如果当前位置 $j$ 不是最小值，那么 $l_j=i$ 或者 $r_j=i$。

而且一定有 $l_i\le l_j$，$r_i\ge r_j$。因为 $a_j>a_i$，所以判断条件会更弱，$[l_j,r_j]$ 形成的区间肯定更小。

所以，当前区间 $[L,R]$ 的最小值 $i$，满足 $r_i-l_i+1$ 最大。

因为整个区间已经被 $i$ 分割开了，所以左右两边的真正的 $a_i$ 的取值不会相互影响。

所以在剩余的数量 $R-L$ 中选出 $i-L$ 个数作为左边的 $a$，剩余的作为右边的 $a$，就可以了。

转移柿子：
$$
Ans(L,R)=\binom{R-L}{i-L}Ans(L,i-1)Ans(i+1,R)
$$
结束状态就是当 $l\ge r$ 时 $Ans(l,r)=1$。

直接计算，最终答案就是 $Ans(1,n)$。

其中，组合数预处理。还有一个 `RMQ` 问题。

你可以使用 `st` 表，复杂度 $O(n\log n)$，复杂度正确，会被卡空间。

你可以使用线段树，复杂度 $O(n\log^2 n)$，跑不满，可以通过。

## Code

把 `modint` 部分省略了。写的时线段树。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=998244353;
const int MAXN=1e6+5,N=1e6;
mint fac[MAXN],inv[MAXN];
inline void init(){
    fac[0]=1;for(int i=1;i<=N;i++)fac[i]=fac[i-1]*i;
    inv[N]=fac[N].inv();for(int i=N-1;i>=0;i--)inv[i]=inv[i+1]*(i+1);
}
inline mint C(int n,int m){
	if(n<m||n<0||m<0)return 0;
	return fac[n]*inv[m]*inv[n-m];
}
int n,ll[MAXN],rr[MAXN];
int l[MAXN],r[MAXN],tong1[MAXN],tong2[MAXN];
inline int _mn(int x,int y){
	if((r[x]-l[x]+1)<(r[y]-l[y]+1))return y;
	return x;
}
#define ls(x) ((x)<<1)
#define rs(x) ((x)<<1|1)
int tr[MAXN<<2];
void build(int l,int r,int q){
	if(l==r){
		tr[q]=l;return ;
	}
	int mid=l+r>>1;
	build(l,mid,ls(q)),build(mid+1,r,rs(q));
	tr[q]=_mn(tr[ls(q)],tr[rs(q)]);
}
int find(int l,int r,int ql,int qr,int q){
	if(ql<=l&&r<=qr)return tr[q];
	int mid=l+r>>1;
	if(ql<=mid&&mid<qr)return _mn(find(l,mid,ql,qr,ls(q)),find(mid+1,r,ql,qr,rs(q)));
	if(ql<=mid)return find(l,mid,ql,qr,ls(q));
	if(mid<qr)return find(mid+1,r,ql,qr,rs(q));
}
inline mint solve(int L,int R){
	if(L>=R)return 1;
	int mn=find(1,n,L,R,1);
	mint ans=C(R-L,mn-L);
	ans*=solve(L,mn-1)*solve(mn+1,R);
	return ans;
}
signed main(){
    cin.tie(0);
    cout.tie(0);
    ios::sync_with_stdio(false);
    init();cin>>n;
    for(int i=1;i<=n;i++)cin>>ll[i],tong1[ll[i]]++;
    for(int i=1;i<=n;i++)cin>>rr[i],tong2[rr[i]]++;
    for(int i=1;i<=n;i++)l[i]=r[i]=-1;
    for(int i=0;i<n;i++)if(tong1[i]){
    	l[i+1]=i;tong1[i]--;
    }
    for(int i=1;i<=n+1;i++)if(tong2[i]){
    	r[i-1]=i;tong2[i]--;
    }
    stack<int>S;
    for(int i=n;i>=1;i--){
        if(l[i]==-1)S.push(i);
        else{
            while(tong1[i-1]){
                l[S.top()]=i-1;
                S.pop();
                tong1[i-1]--;
            }
        }
    }
    stack<int>ed;
    for(int i=1;i<=n;i++){
        if(r[i]==-1)ed.push(i);
        else{
            while(tong2[i+1]){
                r[ed.top()]=i+1;
                ed.pop();
                tong2[i+1]--;
            }
        }
    }
    build(1,n,1);
    cout<<solve(1,n)<<"\n";
}
```
