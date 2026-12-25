一上来的时候没想到反着做，吃了一大坨。

考虑使用 Lucas 定理，把组合数拆开，把 $i,j$ 按照 $k$ 进制拆分，那么 $\binom{i}{j}$ 相当于每一位组合数的乘积。

这个东西模 $p$ 意义下为 $0$，考虑一个组合数为 $0$ 等价于在这一位上 $j>i$，考虑对每一位上都 $j\le i$ 的情况计数，由于我们是按位拆分，启示你想到数位 DP。

状态的设计是套路的，分讨有一大堆。

一个非常不牛的 bug 是，你初始算总的情况数时，比较 $n,m$ 的大小应该用**取模前**的 $n,m$，我因为这个调了一年。
```
ll n,m,k,T,h[N][2][2],cm[N],cn[N];
ll calc(ll _x,ll _y){
    ll x=_x%mod,y=_y%mod;
    if(_x<0||_y<0)return 0;
	if(_x>=_y)return ((y+1)*(y+2)/2)%mod;
	return (((x+1)*(x+2)/2)%mod+((y-x+mod)*(x+1)%mod))%mod;
}
ll dfs(int pos,int si,int sj){
	if(pos==-1)return 1;
	if(h[pos][si][sj]!=-1)return h[pos][si][sj];
	ll res=0,li=si?(cn[pos]-1):(k-1),lj=sj?(cm[pos]-1):(k-1);
	if(si&&sj)res+=(lj<=li)*dfs(pos-1,1,1);
	if(si)res+=dfs(pos-1,1,0)*(min(cn[pos],lj)+1)%mod;
	if(sj)res+=dfs(pos-1,0,1)*max(0ll,li-cm[pos]+1)%mod;
	res+=dfs(pos-1,0,0)*calc(lj,li)%mod;
	res%=mod;
	return h[pos][si][sj]=res;
}
void solve(){
	n=read(),m=read();
    ll ans=calc(m,n)%mod;
	memset(h,-1,sizeof h);
	for(int i=0;i<=64;i++)
		cm[i]=m%k,m/=k;
	for(int i=0;i<=64;i++)
		cn[i]=n%k,n/=k;
	printf("%lld\n",(ans-dfs(64,1,1)+2*mod)%mod);
}
int main(){
	T=read(),k=read();
	while(T--)solve();
}
```
