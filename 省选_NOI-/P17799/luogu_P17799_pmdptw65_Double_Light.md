好题啊！

首先特判掉 $x=y$。接下来设 $x<y$。

手玩一下可以发现，当 $s_x$ 和 $s_y$ 分别是左括号和右括号的时候，答案不会超过 $1$。否则假设路径是 $x\to z_1\to z_2\to y,z_2<x<y<z_1$，那么要求 $[x,z_1]$ 是合法括号序列，$[z_2,y]$ 是合法括号序列，$[z2,z1]$ 是合法括号序列，可以推出来 $[x,y]$ 是合法括号序列。

接下来类似地，我们有：

- 若 $s_x$ 和 $s_y$ 分别是左括号、左括号，若有解则答案是 $2$。
- 若 $s_x$ 和 $s_y$ 分别是右括号、右括号，若有解则答案是 $2$。
- 若 $s_x$ 和 $s_y$ 分别是右括号、左括号，若有解则答案是 $3$。

证明与上面类似。

那么就可以分上面这四种情况求解。根据经典结论，把每个左括号看成 $1$，每个右括号看成 $-1$，那么某个括号序列是合法括号序列等价于每个位置的前缀和 $\geq 0$，并且整个序列的和恰好为 $0$。

考虑用线段树来维护某个区间是否是合法括号序列。假设线段树某个节点管辖区间为 $[l,r]$，则维护：区间和、区间前缀和最小值（前缀和从区间左端点开始加）、区间前缀和最大值，以及一个标记表示是否区间取反。这样容易处理区间修改和区间 check。

但是这样问题没有解决，比如说 $s_x$ 和 $s_y$ 都是左括号的情况，你需要从 $y$ 右侧找到是否存在一个位置 $z$ 满足 $[y,z]$ 合法。显然 $[y,y]$ 区间和是 $1$。那么如果存在某个 $z'$ 满足 $[y,z']$ 区间和 $\leq0$，则一定存在一个 $y\leq z\leq z'$ 满足 $[y,z]$ 区间和是 $0$ 且所有前缀 $\geq 0$。因此存在这样一个位置 $z$ 的合法条件是 $[y,n]$ 的区间前缀和最小值 $\leq 0$。

同理对于 $s_x$ 和 $s_y$ 都是右括号的情况，你需要找到一个 $z'<y$ 满足 $[z',y]$ 前缀和 $\geq 0$。可以差分成 $[1,y]$ 区间和减去 $[1,z'-1]$ 前缀和 $\geq 0$。因此也可以直接用线段树解决。至于最后一种情况只需要判断左边和右边的 $z'$ 同时存在即可。

:::success[代码]
```cpp
#include<iostream>
#define mid ((l+r)/2)
using namespace std;
int n,q;
string s;
struct node{
	int sum,minn,maxn;
};
const int inf=1e9;
struct SGT{
	int sum[800005],minn[800005],maxn[800005],tag[800005];
	void pushup(int x){
		sum[x]=sum[2*x]+sum[2*x+1];
		minn[x]=min(minn[2*x],minn[2*x+1]+sum[2*x]);
		maxn[x]=max(maxn[2*x],maxn[2*x+1]+sum[2*x]);
	}
	void build(int x,int l,int r){
		if(l==r){
			if(s[l]=='(')minn[x]=maxn[x]=sum[x]=1;
			else minn[x]=maxn[x]=sum[x]=-1;
			return ;
		}
		build(2*x,l,mid);build(2*x+1,mid+1,r);
		pushup(x);
	}
	void pushdown(int x){
		if(tag[x]){
			tag[2*x]^=1;tag[2*x+1]^=1;
			sum[2*x]*=-1;
			sum[2*x+1]*=-1;
			swap(minn[2*x],maxn[2*x]);
			swap(minn[2*x+1],maxn[2*x+1]);
			minn[2*x]*=-1;maxn[2*x]*=-1;
			minn[2*x+1]*=-1;maxn[2*x+1]*=-1;
			tag[x]=0;
		}
	}
	void update(int x,int l,int r,int from,int to){
		if(from<=l&&r<=to){
			tag[x]^=1;sum[x]*=-1;
			swap(minn[x],maxn[x]);
			minn[x]*=-1;maxn[x]*=-1;
			return ;
		}
		pushdown(x);
		if(from<=mid)update(2*x,l,mid,from,to);
		if(to>mid)update(2*x+1,mid+1,r,from,to);
		pushup(x);
	}
	node query(int x,int l,int r,int from,int to){
		if(from>to)return {0,inf,-inf};
		if(from<=l&&r<=to)return {sum[x],minn[x],maxn[x]};
		pushdown(x);
		node ans={0,inf,-inf};
		if(from<=mid){
			node p=query(2*x,l,mid,from,to);
			ans.minn=min(ans.minn,p.minn);
			ans.maxn=max(ans.maxn,p.maxn);
			ans.sum+=p.sum;
		}
		if(to>mid){
			node p=query(2*x+1,mid+1,r,from,to);
			ans.minn=min(ans.minn,p.minn+ans.sum);
			ans.maxn=max(ans.maxn,p.maxn+ans.sum);
			ans.sum+=p.sum;
		}
		return ans;
	}
}A;
bool check(int l,int r){
	if(l>r)return 1;
	if(A.query(1,1,n,l,r).minn>=0&&A.query(1,1,n,l,r).sum==0)return 1;
	return 0;
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0); 
	cin>>n>>q>>s;s=" "+s;
	A.build(1,1,n);
	while(q--){
		int opt;cin>>opt;
		if(opt==1){
			int l,r;cin>>l>>r;
			A.update(1,1,n,l,r);
		}
		if(opt==2){
			int x,y;cin>>x>>y;
			if(x==y){
				cout<<0<<'\n';
				continue;
			}
			if(x>y)swap(x,y);
			int X=A.query(1,1,n,x,x).sum,Y=A.query(1,1,n,y,y).sum;
			if(X==1&&Y==-1){
				if(check(x,y))cout<<1<<'\n';
				else cout<<-1<<'\n';
			}
			if(X==1&&Y==1){
				if(check(x,y-1)&&A.query(1,1,n,y,n).minn<=0)cout<<2<<'\n';
				else cout<<-1<<'\n'; 
			}
			if(X==-1&&Y==-1){
				if(check(x+1,y)&&A.query(1,1,n,1,x).sum-min(A.query(1,1,n,1,x-1).minn,0)>=0)cout<<2<<'\n';
				else cout<<-1<<'\n';
			}
			if(X==-1&&Y==1){
				if(check(x+1,y-1)&&A.query(1,1,n,y,n).minn<=0&&A.query(1,1,n,1,x).sum-min(A.query(1,1,n,1,x-1).minn,0)>=0)cout<<3<<'\n';
				else cout<<-1<<'\n';
			}
		}
	}
	return 0;
}
/*
3 1
)()
2 1 3
*/
```
:::
