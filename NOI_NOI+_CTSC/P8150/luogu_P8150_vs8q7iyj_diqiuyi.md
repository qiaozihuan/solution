为什么这题之前一直是蓝啊？

一个不用三分的但可能更加繁琐的做法。

记 $f(l,r)=\left(\sum_{k=l}^r a_k\right)-\left(\min_{k=l}^r a_k\right)$，$p_i=f(1,i)-f(1,i-1)$，$s_i=f(i,n)-f(i+1,n)$（$l>r$ 时 $f(l,r)=\infin$）。

$p_i=\max(\min_{j<i}a_j,a_i)$，$s_i$ 类似，注意到如果知道 $p$ 和 $s$，则除了最小值以外的所有数都可以确定为 $\min(p_i,s_i)$。然后次小值出现了 $2$ 遍，用 $2$ 操作确定即可，可以获得 25pts。

考虑优化。其实确定一个数只要在它不是前缀 $\min$ 时知道 $p_i$ 或者在它不是后缀 $\min$ 时知道 $s_i$。

考虑类似分治的结构，假设目前只有 $[l,r]$ 未确定。记 $m=\frac{l+r}{2}$。可以用 $f(l,r)-f(l,m)-f(m+1,r)$ 得到 $\max(\min_{j\in[l,m]}a_j,\min_{j\in[m+1,r]}a_j)$，记它的值为 $k$。考虑从 $m$ 往两边走。对于左侧询问 $s_i$，对于右侧询问 $p_i$，直到询问到 $k$ 为止。容易说明两边都会询问到一个 $k$。（注意到在询问到 $k$ 前的所有位置问到的信息足以确定答案）

然后对于停下来的位置单独查询 $p,s$。如果 $k$ 不是全局次小值，那么就可以确定哪个是 $k$，那就可以把 $k$ 所在半区的值全部问出来，递归处理尚未确定的位置即可。如果 $k$ 是全局次小值，那就用 $2$ 操作把这两个位置确定，然后容易得到剩下位置的答案。

操作 $1$ 会使用 $n+O(\log n)$ 次，操作 $2$ 会使用 $2$ 次，可以通过。
```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
#define uint unsigned int
using namespace std;

ull query(int l, int r);
uint get(int x);
ull mp[2][1000005];
bitset<1000005> vis[2];
int n;
ull qry(int l,int r){
	if(l==r) return 0;
	if(l==1){
		if(!vis[0][r]) mp[0][r]=query(1,r),vis[0][r]=1;
		return mp[0][r];
	}
	if(r==n){
		if(!vis[1][l]) mp[1][l]=query(l,n),vis[1][l]=1;
		return mp[1][l];
	}
	return query(l,r);
}
void solve(int l,int r,vector<uint> &ans){
	if(r-l<=6){
		for(int i=l+1;i<=r;i++) ans[i-1]=qry(1,i)-qry(1,i-1);
		for(int i=r-1;i>=l;i--) ans[i-1]=(i==l?qry(i,n)-qry(i+1,n):min((ull)ans[i-1],qry(i,n)-qry(i+1,n)));
		uint mn=ans[l-1];
		for(int i=l;i<=r;i++) mn=min(mn,ans[i-1]);
		int p1=-1,p2=-1;
		for(int i=l;i<=r;i++)
			if(ans[i-1]==mn){
				if(p1==-1) p1=i;
				else p2=i;
			}
		if(get(p1)==mn) ans[p2-1]=get(p2);
		else ans[p1-1]=get(p1);
		return ;
	}
	int mid=l+r>>1,p1=-1,p2=-1;
	uint mx=qry(l,r)-qry(l,mid)-qry(mid+1,r);
	for(int i=mid;i>=l;i--){
		if(qry(i,n)-qry(i+1,n)==mx){
			p1=i;
			break;
		}
		ans[i-1]=qry(i,n)-qry(i+1,n);
	}
	for(int i=mid+1;i<=r;i++){
		if(qry(1,i)-qry(1,i-1)==mx){
			p2=i;
			break;
		}
		ans[i-1]=qry(1,i)-qry(1,i-1);
	}
	assert(p1>=0||p2>=0);
	uint v1=(p1==1?qry(p1,n)-qry(p1+1,n):min(qry(1,p1)-qry(1,p1-1),qry(p1,n)-qry(p1+1,n))),
	v2=(p2==n?qry(1,p2)-qry(1,p2-1):min(qry(1,p2)-qry(1,p2-1),qry(p2,n)-qry(p2+1,n)));
	if(v1<mx){
		for(int i=p2;i<=r;i++) ans[i-1]=qry(1,i)-qry(1,i-1);
		return solve(l,p1,ans);
	}
	if(v2<mx){
		for(int i=p1;i>=l;i--) ans[i-1]=qry(i,n)-qry(i+1,n);
		return solve(p2,r,ans);
	}
	v1=get(p1),v2=get(p2);
	for(int i=p2;i<=r;i++) ans[i-1]=qry(1,i)-qry(1,i-1);
	for(int i=p1;i>=l;i--) ans[i-1]=qry(i,n)-qry(i+1,n);
	ans[p1-1]=v1,ans[p2-1]=v2;
}
vector<uint32_t> recover(int N) {
	vector<uint32_t> ans(N);
	n=N,solve(1,n,ans);
	return ans;
}
```
