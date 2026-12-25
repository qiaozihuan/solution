~~煎蛋题。~~

容易想到，若旅馆合法，一定存在一种方式一遍收集完所有钥匙。那么在最开始收集完所有钥匙是不劣的，这个可以用 BFS 解决。

如何放置钥匙呢？首先易得一个钥匙重新放置后，不会再捡起。但钥匙的放置顺序可能是多线程的，很难确定。套路地想到“**正难则反**”。

具体地，如果每个房间中没有放置开这个房间的钥匙，则我们重新拾起钥匙的过程就是放置钥匙的倒序。这个可以对 $f$ 做一遍类似于 $s$ 的判断 BFS。

接下来还剩特殊情况：

1. 房间预定放置开这个房间门的钥匙。则要注意，在第二遍 BFS 时，可以因为门颜色等于预定钥匙颜色而开门。

2. 原始钥匙等于预定钥匙。还是要尽可能拿这类钥匙，因为它们可能会开一圈其他的门再回来，注意要区分这类钥匙和特殊情况 1 的钥匙。

~~代码实现也很煎蛋。~~

```cpp
inline void add_ed(int x,int y){
	ed[x].pb(y),ed[y].pb(x);
}
inline bool check(int a[]){
	for(int i=1;i<=n;i++) vis[i]=flg[i]=p[i]=0,Clean(con[i]);
	vis[1]=1;
	que[1]=ql=qr=1;
	while(ql<=qr){
		int u=que[ql++];
		p[u]=1;
		for(auto v:con[a[u]]) que[++qr]=v;
		Clean(con[a[u]]),flg[a[u]]=1;
		for(auto v:ed[u]) 
			if(!vis[v]){
				vis[v]=1;
				if(flg[c[v]]||(cla[v]&&c[v]==a[v])) que[++qr]=v;
				else con[c[v]].pb(v);
			}
	}
	bool bo=1;
	for(int i=2;i<=n;i++) bo&=p[i]|d[i];
	return bo;
}
inline bool solve(){
	if(!check(s)) return 0;
	for(int i=1;i<=n;i++) cla[i]=p[i];
	return check(f);
}
int main(){
	int ti=read();
	while(ti--){
		for(int i=1;i<=n;i++) Clean(ed[i]),d[i]=cla[i]=0;
		n=read(),m=read();
		for(int i=1;i<=n;i++) c[i]=read();
		for(int i=1;i<=n;i++) s[i]=read();
		for(int i=1;i<=n;i++) f[i]=read(),d[i]=s[i]==f[i];
		for(int i=1;i<=m;i++) add_ed(read(),read());
		printf("%s\n",solve()?"YES":"NO");
	}
	return 0;
}
```
