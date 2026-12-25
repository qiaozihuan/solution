神秘题。

首先考虑，假设我第一步交换 $a_x,a_y$，如果 $a_x\ne a_y$，无论两者中哪个是 $1$，最后都会归到同一个方案。在模二意义下就是 $0$ 了，不需要考虑。

思考一个复杂度正确的爆搜，对于每个位置，我们只有在这个位置会影响下一步操作的时候，才对这两个值进行搜索。

具体地，假设我们操作 $x,y$。

若 $x,y$ 均未确定，我们为 $a_x,a_y$ 同时钦定一个值 $0/1$，状态数乘以 $2$。

若 $x,y$ 只有一个被确定，发现只需要看那一个确定的值就可以确定是交换还是不换，状态数不变。

若 $x,y$ 都被确定，直接交换即可。

状态数是 $O(2^{\frac n 2})$ 的，可以通过。
::::info[code]
```
const int N=1e3+5;
int n,m,T;
bool vis[N];
int ans[N];
int v[N];
int x[N],y[N];
void dfs(int u){
	if(u==m+1){
		int ct1=0;
		for(int i=1;i<=n;i++)if(vis[i]&&v[i])ct1++;
		for(int l=1;l<=n;l++){
			int ct=0,fl=1;
			for(int r=l;r<=n;r++){
				if(vis[r]&&v[r])ct++;
				if(vis[r]&&(!v[r]))fl=0;
				if(fl&&(ct==ct1))ans[r-l+1]^=1;
			}
		}
		return ;
	}
	int X=x[u],Y=y[u];
	if(vis[X] && vis[Y]){
		int o=(v[X]>v[Y]);
		if(o)swap(v[X],v[Y]);
		dfs(u+1);
		if(o)swap(v[X],v[Y]);
	}
	else if(!vis[X] && !vis[Y]){
		vis[X]=vis[Y]=1;
		v[X]=v[Y]=1;
		dfs(u+1);
		v[X]=v[Y]=0;
		dfs(u+1);
		vis[X]=vis[Y]=0;
	}
	else if(vis[X]){
		int o=v[X];
		if(o)swap(v[X],v[Y]),swap(vis[X],vis[Y]);
		dfs(u+1);
		if(o)swap(v[X],v[Y]),swap(vis[X],vis[Y]);
	}
	else if(vis[Y]){
		int o=v[Y];
		if(!o)swap(v[X],v[Y]),swap(vis[X],vis[Y]);
		dfs(u+1);
		if(!o)swap(v[X],v[Y]),swap(vis[X],vis[Y]);
	}
}
int main(){
	n=read(),m=read();
	for(int i=1;i<=m;i++)x[i]=read(),y[i]=read();
	dfs(1);
	for(int i=1;i<=n;i++)printf("%d ",ans[i]);
}
```
::::
