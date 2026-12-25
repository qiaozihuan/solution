## 题意

给定一个 $n\times m$ 的矩阵，求有多少个子矩阵满足对于任意矩阵内的数 $(i,j)$，$a_{i,j}<\min(a_{r1,j},a_{r2,j},a_{i,c1},a_{i,c2})$，其中 $r1,r2$ 为矩阵的上下边界，$c1,c2$ 为左右边界。

## Solution

我们不妨先弱化条件，对于每一列求有多少满足条件的上下边界，我们发现对于每一列合法的 $(r1,r2)$ 只有 $O(n)$ 个，证明如下：

枚举 $r2$，则合法的 $r1$ 一定是 $[1,r2]$ 的后缀最大值，并且要满足 $[r1+1,r2-1]$ 的最大值 $< a_{r2,j}$，那么**至多有一个 $r1$ 会使得 $a_{r1,j}>a_{r2,j}$**，而 $a_{r1,j}\le a_{r2,j}$ 的 $r1$ 在下一步就不是后缀最大值了，因此合法点对只有 $O(n)$ 个。

而后缀最大值不难用单调栈维护，那么我们枚举右下角的数 $(i,j)$，设 $(r1,r2)$ 为上下边界，$x$ 表示前面有连续 $x$ 列也包含 $(r1,r2)$ 这个边界，则我们要计数的相当于求有多少个 $c1\in [j-x,j-1]$，使得对于任意 $i\in[r1+1,r2)$，满足 $(c1,j+1)$ 是一个合法的左右边界，我们发现这形如一个二维偏序问题，直接离线下来，在处理左右边界时边处理边用树状数组扫描线做即可。

时间复杂度 $O(nm\log n)$。

::::success[Code]
```cpp
int a[N][N],stk[N][N],n,m,top[N],ok[N][N];
ll ans;
priority_queue<pair<int,int>>q[N][N];
struct BIT{
	int tr[N];
	int lowbit(int x){return x&(-x);}
	void add(int x,int v){
		while(x<=n){
			tr[x]+=v;
			x+=lowbit(x);
		}
	}
	int query(int x){
		ll res(0);
		while(x){
			res+=tr[x];
			x-=lowbit(x);
		}
		return res;
	}
}T; 
int main(){
	n=read(),m=read();
	for(int i=1;i<=n;++i)
		for(int j=1;j<=m;++j)
			a[i][j]=read();
	for(int i=1;i<n;++i){
		for(int j=1;j<=m;++j){
			while(top[j]&&a[i][j]>=a[stk[j][top[j]]][j])--top[j];
			stk[j][++top[j]]=i;
			for(int k=top[j]-1;k&&a[stk[j][k+1]][j]<a[i+1][j];--k){
				int l=stk[j][k];
				ok[l][j]=(j==1||!ok[l][j-1]?j:ok[l][j-1]);
				q[i][j].push({ok[l][j]-1,i-l});
			}
		}
		for(int j=1;j<=m;++j)
			for(int k=top[j]-1;k&&a[stk[j][k+1]][j]<a[i+1][j];--k){
				int l=stk[j][k];
				ok[l][j]=0;
			}
	}
	memset(top,0,sizeof(top));
	for(int j=1;j<m;++j){
		for(int i=1;i<=n;++i){
			while(top[i]&&a[i][j]>=a[i][stk[i][top[i]]])--top[i];
			stk[i][++top[i]]=j;
			for(int k=top[i]-1;k&&a[i][stk[i][k+1]]<a[i][j+1];--k){
				int l=stk[i][k];
				while(!q[i][j].empty()&&q[i][j].top().first>l){
					int x=q[i][j].top().second;
					q[i][j].pop();
					ans+=T.query(x);
				}
				ok[i][l]=(i==1||!ok[i-1][l]?1:ok[i-1][l]+1);
				T.add(ok[i][l]+1,-1);
				T.add(1,1);
			}
			while(!q[i][j].empty()){
				int x=q[i][j].top().second;
				q[i][j].pop();
				ans+=T.query(x);
			}
			for(int k=top[i]-1;k&&a[i][stk[i][k+1]]<a[i][j+1];--k){
				int l=stk[i][k];
				T.add(ok[i][l]+1,1);
				T.add(1,-1);
			}
		}
		for(int i=1;i<=n;++i)
			for(int k=top[i]-1;k&&a[i][stk[i][k+1]]<a[i][j+1];--k){
				int l=stk[i][k];
				ok[i][l]=0;
			}
	}
	write(ans);
	return 0;
}
```
::::
