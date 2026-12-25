首先发现队列长度一定单调不减，即若一个元素既不是队首也不是队尾，则其一定不会在未来成为队首或队尾，亦不会被弹出。于是可以分队首和队尾考虑。

考虑队首。观察到当前的队首元素一定是前缀 $\max$，而且每个严格前缀 $\max$ 都会进入队首并被弹出，只有最后一个会被留下，而其它元素一定只会进入队尾。这启示我们把对前缀 $\max$ 产生贡献的元素单独剥离出来。

设 $b_i$ 为 $a_{l\sim r}$ 中**不是**严格前缀 $\max$ 中的第 $i$ 项，则 $b_i$ 一定会被压入队尾。观察到此时 $b_i$ 会被弹出当且仅当 $b_i<b_{i+1}$，于是只要算 $b$ 中 $b_i<b_{i+1}$ 的数量，可以用线段树动态维护，记其为 $\text{cnt}$。

考虑如何得到 $b_i$，实际上就是要维护前缀严格 $\max$，显然单调栈。离线处理询问，按 $l$ 从大到小排序，设当前处理到了 $l=k$，则将 $a_k$ 压入单调栈，并将过程中从单调栈中弹出的元素贡献到 $b$。设 $a_{l\sim r}$ 中前缀严格 $\max$ 的数量为 $s$，答案即为 $r-l-s-\text{cnt}+2$。

时间复杂度 $O(n\log n)$，空间 $O(n)$。

:::info[代码] 
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
namespace fastio{...}
using fastio::read;
using fastio::write;
typedef long long ll;
const int N=5e5+5,inf=2e9;
struct Node{
    int cnt,lval,rval;
    Node(){
        cnt=0;
		lval=rval=inf;
    }
};
struct segtree{
    Node merge(const Node &a,const Node &b){
    	Node c;
    	c.cnt=a.cnt+b.cnt+(b.lval<inf&&a.rval<b.lval);
        c.lval=(a.lval<inf?a.lval:b.lval);
        c.rval=(b.rval<inf?b.rval:a.rval);
        return c;
	}
    Node a[N*4];
    void modify(int u,int L,int R,int v,int d){
        if(L==R){
            a[u].lval=a[u].rval=d;
            return ;
        }
        int mid=L+R>>1;
        if(v<=mid) modify(u*2,L,mid,v,d);
        else modify(u*2+1,mid+1,R,v,d);
        pushup(u);
    }
    void pushup(int u){
        a[u]=merge(a[u*2],a[u*2+1]);
    }
    Node query(int u,int L,int R,int l,int r){
    	if(l<=L&&R<=r) return a[u];
    	int mid=L+R>>1;
    	if(l<=mid&&r>mid) return merge(query(u*2,L,mid,l,r),query(u*2+1,mid+1,R,l,r));
    	if(l<=mid) return query(u*2,L,mid,l,r);
    	return query(u*2+1,mid+1,R,l,r);
	}
}seg;
int n,q;
int a[N];
struct Query{
	int l,r,i;
}b[N];
int ans[N];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
    read(n); read(q);
    for(int i=1;i<=n;i++){
        read(a[i]);
    }
    for(int _=1;_<=q;_++){
        read(b[_].l);
        read(b[_].r);
        b[_].i=_;
    }
    sort(b+1,b+n+1,[&](Query &a,Query &b){
    	return a.l>b.l;
	});
	vector<int> stk;
	int p=n;
    for(int i=1,j;i<=q;i=j){
    	for(j=i;j<=n&&b[i].l==b[j].l;j++);
    	for(;p>=b[i].l;p--){
	    	while(stk.size()&&a[stk.back()]<=a[p]){
	    		seg.modify(1,1,n,stk.back(),a[stk.back()]);
	    		stk.pop_back();
			}
			stk.push_back(p);
		}
		for(int k=i;k<j;k++){
			int l=0,r=stk.size(),mid;
			while(l<r){
				mid=l+r>>1;
				if(stk[mid]>b[k].r) l=mid+1;
				else r=mid;
			}
			int res=(int)stk.size()-l;
			ans[b[k].i]=b[k].r-b[k].l-res-seg.query(1,1,n,b[k].l,b[k].r).cnt+2;
		}
	}
	for(int i=1;i<=q;i++) write(ans[i],'\n');
	return 0;
}
```
:::
