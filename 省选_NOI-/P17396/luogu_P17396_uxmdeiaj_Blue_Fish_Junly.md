依然是多次转化问题的套路题。

$x$ 的差和 $y$ 的差必须来源于同一对元素。这个限制很烦，考虑曼哈顿转切比雪夫。

具体来说，设 $a_i=x_i+y_i$，$b_i=x_i-y_i$，这样 $(x,y)$ 意义下的曼哈顿距离等同于 $(a,b)$ 意义下的切比雪夫距离（即 $\max \{\Delta a,\Delta b\}$）。

来化简题目中的式子：

$$
\begin{align}
\textrm{answer} &= \max_{l \le i,j \le r \land c_i \neq c_j}\{ |x_i-x_j|+|y_i-y_j| \}\\
&= \max_{l \le i,j \le r \land c_i \neq c_j}\{  \max\{|x_i+y_i-x_j-y_j|,|x_i-y_i-x_j+y_j|\}\}\\
&= \max_{l \le i,j \le r \land c_i \neq c_j}\{  \max\{|a_i-a_j|,|b_i-b_j|\}\}\\
&= \max \{ \max_{l \le i,j \le r \land c_i \neq c_j}\{ |a_i-a_j| \}, \max_{l \le i,j \le r \land c_i \neq c_j}\{ |b_i-b_j| \} \} \\
\end{align}
$$

这样只用分开考虑即可。

问题变为，给定一个序列，每次可以支持：

- 修改一个点的值；
- 修改一个点的颜色；
- 询问 $[l,r]$ 中，颜色不同的两个元素的差的最大值。

考虑维护最大值和最小值，若其颜色不同则产生答案。若颜色相同，则我们还需要排除这种颜色并产生新的最大值和最小值，以与原本的最大最小值产生新的答案。容易证明，答案只可能出现在这些元素的减法结果内。

直接使用线段树维护整个过程，时间复杂度 $\mathcal{O}((n+m) \log n)$。

```cpp line-numbers
#include<bits/stdc++.h>
#define ll long long
#define N 500002
#define inf 1000000000000000000ll
using namespace std;
int T,n,m,L,R;
ll U,C,opt,x[N],y[N],c[N];
ll X,Y;
struct Node{
	ll maxn,maxcol; // 最大值和其颜色
	ll maxs,maxsol; // 次大值和其颜色（保证和最大值颜色不同）
	ll minn,mincol; // 最小值和其颜色
	ll mins,minsol; // 次小值和其颜色（保证和最小值颜色不同）
	Node(){
		maxn=maxs=-inf;
		minn=mins=inf;
		maxcol=maxsol=mincol=minsol=-1;
	};
};
inline Node merge(Node a,Node b){
	Node res=Node();
	if(a.maxn>b.maxn){
		res.maxn=a.maxn;
		res.maxcol=a.maxcol;
		if(a.maxs>b.maxn){
			res.maxs=a.maxs;
			res.maxsol=a.maxsol;
		}else{
			if(a.maxcol!=b.maxcol){
				res.maxs=b.maxn;
				res.maxsol=b.maxcol;
			}else{
				if(a.maxs>b.maxs or b.maxsol==a.maxcol){
					res.maxs=a.maxs;
					res.maxsol=a.maxsol;
				}else{
					res.maxs=b.maxs;
					res.maxsol=b.maxsol;
				}
			}
		}
	}else if(a.maxn<b.maxn){
		swap(a,b);
		res.maxn=a.maxn;
		res.maxcol=a.maxcol;
		if(a.maxs>b.maxn){
			res.maxs=a.maxs;
			res.maxsol=a.maxsol;
		}else{
			if(a.maxcol!=b.maxcol){
				res.maxs=b.maxn;
				res.maxsol=b.maxcol;
			}else{
				if(a.maxs>b.maxs or b.maxsol==a.maxcol){
					res.maxs=a.maxs;
					res.maxsol=a.maxsol;
				}else{
					res.maxs=b.maxs;
					res.maxsol=b.maxsol;
				}
			}
		}
	}else{
		if(a.maxcol!=b.maxcol){
			res.maxn=a.maxn;
			res.maxcol=a.maxcol;
			res.maxs=b.maxn;
			res.maxsol=b.maxsol;
		}else{
			res.maxn=a.maxn;
			res.maxcol=a.maxcol;
			if(a.maxs>b.maxs){
				res.maxs=a.maxs;
				res.maxsol=a.maxsol;
			}else{
				res.maxs=b.maxs;
				res.maxsol=b.maxsol;
			}
		}
	}
	if(a.minn<b.minn){
		res.minn=a.minn;
		res.mincol=a.mincol;
		if(a.mins<b.minn){
			res.mins=a.mins;
			res.minsol=a.minsol;
		}else{
			if(a.mincol!=b.mincol){
				res.mins=b.minn;
				res.minsol=b.mincol;
			}else{
				if(a.mins<b.mins or b.minsol==a.mincol){
					res.mins=a.mins;
					res.minsol=a.minsol;
				}else{
					res.mins=b.mins;
					res.minsol=b.minsol;
				}
			}
		}
	}else if(a.minn>b.minn){
		swap(a,b);
		res.minn=a.minn;
		res.mincol=a.mincol;
		if(a.mins<b.minn){
			res.mins=a.mins;
			res.minsol=a.minsol;
		}else{
			if(a.mincol!=b.mincol){
				res.mins=b.minn;
				res.minsol=b.mincol;
			}else{
				if(a.mins<b.mins or b.minsol==a.mincol){
					res.mins=a.mins;
					res.minsol=a.minsol;
				}else{
					res.mins=b.mins;
					res.minsol=b.minsol;
				}
			}
		}
	}else{
		if(a.mincol!=b.mincol){
			res.minn=a.minn;
			res.mincol=a.mincol;
			res.mins=b.minn;
			res.minsol=b.minsol;
		}else{
			res.minn=a.minn;
			res.mincol=a.mincol;
			if(a.mins<b.mins){
				res.mins=a.mins;
				res.minsol=a.minsol;
			}else{
				res.mins=b.mins;
				res.minsol=b.minsol;
			}
		}
	}
	return res;
}
struct SegmentTree{
	Node seg[N];
	#define lc (p<<1)
	#define rc (lc|1)
	inline void pushup(int p){
		seg[p]=merge(seg[lc],seg[rc]);
	}
	inline void build(int p,int l,int r,bool typ){
		if(l==r){
			seg[p]=Node();
			seg[p].maxn=seg[p].minn=(typ?y[l]:x[l]);
			seg[p].maxcol=seg[p].mincol=c[l];
			return;
		}
		int mid=(l+r)>>1;
		build(lc,l,mid,typ);
		build(rc,mid+1,r,typ);
		pushup(p);
	}
	/*
	情况一：如果是改坐标，则 typ=0
	情况二：如果是改颜色，则 typ=1
	我们都可以用相同的一套 pushup 策略来去做它
	*/
	inline void modify(int p,int l,int r,int s,ll del,bool typ){
		if(l==r){
			if(typ==0) seg[p].maxn+=del, seg[p].minn+=del; 
			else seg[p].maxcol=seg[p].mincol=del;
			return;
		}
		int mid=(l+r)>>1;
		if(s<=mid) modify(lc,l,mid,s,del,typ);
		else modify(rc,mid+1,r,s,del,typ);
		pushup(p);
	}
	inline Node query(int p,int l,int r,int s,int t){
		if(s<=l and r<=t) return seg[p];
		int mid=(l+r)>>1; Node ans=Node();
		if(s<=mid) ans=query(lc,l,mid,s,t);
		if(t>mid) ans=merge(ans,query(rc,mid+1,r,s,t));
		return ans;
	}
}sega,segb; // 一个维护新的横坐标，一个维护新的纵坐标
inline void solve(){
	cin>>n>>m;
	for(int i=1; i<=n; i++){
		cin>>x[i]>>y[i]>>c[i];
		x[i]+=y[i]; y[i]=x[i]-2*y[i]; // 转化为切比雪夫距离
	}
	sega.build(1,1,n,0);
	segb.build(1,1,n,1);
	while(m--){
		cin>>opt;
		switch(opt){
			case 1:{
				cin>>U>>X>>Y;
				X+=Y; Y=X-2*Y;
				sega.modify(1,1,n,U,X,0);
				segb.modify(1,1,n,U,Y,0);
				break;
			}
			case 2:{
				cin>>X>>Y;
				sega.modify(1,1,n,X,Y,1);
				segb.modify(1,1,n,X,Y,1);
				break;
			}
			default:{
				cin>>L>>R;
				Node cura=sega.query(1,1,n,L,R);
				Node curb=segb.query(1,1,n,L,R);
				ll ans=0;
				if(cura.maxcol!=cura.mincol) ans=max(ans,cura.maxn-cura.minn);
				else ans=max(ans,cura.maxn-cura.mins), ans=max(ans,cura.maxs-cura.minn);
				if(curb.maxcol!=curb.mincol) ans=max(ans,curb.maxn-curb.minn);
				else ans=max(ans,curb.maxn-curb.mins), ans=max(ans,curb.maxs-curb.minn);
				cout<<ans<<"\n";
				break;
			}
		}
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin>>T;
	for(int i=1; i<=T; i++){
		cout<<"Case #"<<i<<":\n";
		solve();
	}
	return 0;
}
```
