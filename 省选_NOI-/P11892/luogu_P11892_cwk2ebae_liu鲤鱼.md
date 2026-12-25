## 思路
肯定不能把所有坐标全部存下来，考虑转化。

这题最难的地方就在于把坐标轴上的数看作点，那么一个坐标 $(x,y)$ 就是连接第 $x$ 行与第 $y$ 列的边。

当 $(x_1,y_1)$ 没有灯芯时，及 $x_1$、$y_1$ 之间没有连边，要想点燃它就需要经过 $(x_1,y_2)$、$(x_2,y_2)$、$(x_2,y_1)$ 三个点，也就是 $x_1$ 到 $y_1$ 的**最短路**。

于是转化为：在新建的图上，求 $1(x)$、$1(y)$、$m(y)$ 三点间的最小联通代价。

从三点出发各跑一边 bfs，求出到所有点的距离，再枚举中转点求最小值即可。

## 代码
```cpp
ll t,n,m,k,d[3][2*N],ans;
vector<ll> e[2*N];
queue<ll> q;
inline void bfs(ll f){
	while(!q.empty()){
		ll u=q.front();
		q.pop();
		for(ll v: e[u]){
			if(d[f][v]!=1e15) continue;
			d[f][v]=d[f][u]+1;
			q.push(v);
		}
	}return;
}
int main(){
	t=read();
	while(t--){
		n=read(),m=read(),k=read();
		for(ll i=1;i<=n+m;i++){
			d[0][i]=d[1][i]=d[2][i]=1e15;
			e[i].clear();
		}
		while(k--){
			ll x=read(),y=read()+n;
			e[x].push_back(y);
			e[y].push_back(x);
		}
		q.push(1);
		d[0][1]=0;
		bfs(0);
    
		q.push(n+1);
		d[1][n+1]=0;
		bfs(1);
    
		q.push(n+m);
		d[2][n+m]=0;
		bfs(2);
    
		ans=1e15;
		for(ll i=1;i<=n+m;i++)
			ans=min(ans,d[0][i]+d[1][i]+d[2][i]);
		if(ans==1e15) ans=-1;
		write(ans),putchar('\n');
	}
	return 0;
}
```
