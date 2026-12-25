Ynoi 最简单的一题，不用任何数据结构。

设置阈值 $B$。

如果某一列( $x$ 等于某个值)元素个数小于 $B$，称之为小列。否则为大列。修改小列时直接在对应行上暴力修改，修改大列时直接在列上打上乘方标记。根据费马小定理，这里的乘方标记需要对 $10^9+6$ 取模。

询问时只需要看大列。首先预处理出这一行在哪些大列上有元素，然后暴力扫一遍就可以了......计算时使用快速幂。

复杂度 $O(nB+\frac{n\log V}{B})$，当 $B=5000$ 时可以直接过。

```cpp
bool isb[N];
vector<pii> g[N],f[N];
vector<ll> big;
signed main(){
	n=read(),m=read();
	B=5001;
	for(int i=1;i<=n;i++){
		ll x=read(),y=read(),v=read();
		g[x].push_back(mp(y,v));
	}
	for(int i=1;i<=n;i++){
		if(g[i].size()>B){
			big.push_back(i);
			isb[i]=true;
			pw[i]=1;
			for(unsigned j=0;j<g[i].size();j++){
				ll y=g[i][j].fi,v=g[i][j].se;
				f[y].push_back(mp(i,v));
			}
		}else{
			for(unsigned j=0;j<g[i].size();j++){
				(add[g[i][j].fi]+=g[i][j].se)%=mod;
			}
		}
	}
	while(m--){
		ll opt=read();
		if(opt==1){
			ll x=read();
			if(isb[x]){
				pw[x]=pw[x]*2%(mod-1);
			}else{
				for(unsigned j=0;j<g[x].size();j++){
					add[g[x][j].fi]-=g[x][j].se;
					(g[x][j].se*=g[x][j].se)%=mod;
					(add[g[x][j].fi]+=g[x][j].se+mod)%=mod;
				}
			}
		}else{
			ll y=read(),ans=add[y];
			for(unsigned j=0;j<f[y].size();j++){
				(ans+=qpow(f[y][j].se,pw[f[y][j].fi]))%=mod;
			}
			printf("%lld\n",ans);
		}
	}
	return 0;
}
```
