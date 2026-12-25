一眼 dp。看一眼数据范围，很小啊，肯定高维 dp。

状态 $dp_{r,a,b}$，即为共同剩余的价钱、分别剩余的价钱。

不难发现，最优排列肯定是两个人都买，到只有一个人买，到没人买。

将价格从大到小往里加一定会加出这种效果。

dp 是简单的。

:::success[code]
```cpp
const int N=205;
ll f[N][N][N];
struct no{
	int c,u,v;
}a[N];
int n,A,B;
void ckmax(ll &x,ll y){
	x=max(x,y);
}
void MAIN(){
	cin>>n>>A>>B;
	For(i,1,n) cin>>a[i].c>>a[i].u>>a[i].v;
	sort(a+1,a+n+1,[](no x,no y){return x.c>y.c;});
	me(f,neg);
	For(i,0,min(A,B)) f[i][A-i][B-i]=0;
	For(i,1,n){
		For(r,0,min(A,B)){
			For(k1,0,A-r)For(k2,0,B-r){
				if(f[r][k1][k2]==neg) continue;
				if(r>=a[i].c)  ckmax(f[r-a[i].c][k1][k2],f[r][k1][k2]+a[i].u+a[i].v);
				if(k1>=a[i].c&&k2<a[i].c) ckmax(f[r][k1-a[i].c][k2],f[r][k1][k2]+a[i].u);
				if(k2>=a[i].c&&k1<a[i].c) ckmax(f[r][k1][k2-a[i].c],f[r][k1][k2]+a[i].v);
			}
		}
	}
	ll ans=neg;
	For(k1,0,A)For(k2,0,B) ans=max(ans,f[0][k1][k2]);
	cout<<ans<<endl;
}
```
:::
