注意到优秀子序列的限制其实就是每个二进制位上最多出现一个 $1$，那么 $\varphi\left(1+\sum\limits_{i=1}^m a_{b_i}\right)$ 就可以转化为 $\varphi\left(1+\bigvee\limits_{i=1}^m a_{b_i}\right)$。

设 $f_s$ 表示按位或是 $s$ 的子序列的个数，$g_s$ 表示 $a$ 中 $a_i=s$ 的 $a_i$ 的数量，容易得到转移方程：
$$
f_s=\sum\limits_{\text{lowbit}(s) \subseteq t \subseteq s}f_{s-t}g_{t}
$$
其中要求 $\text{lowbit(s)} \subseteq t$ 是为了做到不重。

可以考虑按照 $\text{lowbit}(s)$ 从大到小转移，每次只用 $\text{lowbit}(t)>i$ 的 $t$ 做子集卷积，计算出 $\text{lowbit}(s)=i$ 的 $f_s$，那么总复杂度是 $\mathcal O\left(\sum\limits_{i=1}^{\log V} i^22^i\right)=\mathcal O(V \log^2 V)$。

注意 $g_0$ 要特殊处理一下：转移时不考虑 $g_0$，转移结束后再给每个 $f_s$ 乘上 $2^{g_0}$。线性筛求出 $\varphi(i)$，答案即为 $\sum\limits_{s=0}^{V-1} f_s \times\varphi(s+1) $。

时间复杂度 $\mathcal O(n+V \log^2 V)$。


```c++
const int N=1e6+5,L=18,V=1<<18,mod=1e9+7;
int n,f[L+1][V],g[L+1][V],h[L+1][V],F[N],G[N],popcnt[V],lowbit[V],phi[V+1],pri[V+1],tot,ans,pw=1;
bool vis[V+1];
void add(int &a,int b){
	a+=b;
	if(a>=mod) a-=mod;
}
void init(){
	phi[1]=1;
	for(int i=2;i<=V;i++){
		if(!vis[i]) pri[++tot]=i,phi[i]=i-1;
		for(int j=1;i*pri[j]<=V&&j<=tot;j++){
			int k=i*pri[j];
			vis[k]=1,phi[k]=phi[i]*(pri[j]-1);
			if(i%pri[j]==0){phi[k]=phi[i]*pri[j];break;}
		}
	}
}
void FMT(int V,int *f,int c){
	for(int k=1;k<V;k<<=1){
		for(int i=0;i<V;i++){
			if(i&k) continue;
			if(c==1) add(f[i|k],f[i]);
			else add(f[i|k],mod-f[i]);
		}
	}
}
void solve(){
	init(),lowbit[0]=1,F[0]=1;
	for(int i=0;i<V;i++) for(int j=1;j<V;j<<=1) if(i&j) popcnt[i]++;
	for(int i=1;i<V;i++) lowbit[i]=i&-i;
	cin>>n;
	for(int i=0,a;i<n;i++) cin>>a,G[a]++;
	for(int p=L-1;p>=0;p--){
		int B=1<<p,m=L-p,W=1<<m;
		for(int k=0;k<=m;k++) memset(f[k],0,W*4),memset(g[k],0,W*4),memset(h[k],0,W*4);
		for(int i=0;i<V;i+=B+B) f[popcnt[i]][i>>p]=F[i];
		for(int i=B;i<V;i+=B+B) g[popcnt[i]][i>>p]=G[i];
		for(int i=0;i<m;i++) FMT(W,f[i],1);
		for(int j=1;j<=m;j++) FMT(W,g[j],1);
		for(int k=1;k<=m;k++){
			for(int i=0;i<k;i++){
				int j=k-i;
				for(int x=0;x<W;x++) add(h[k][x],1ll*f[i][x]*g[j][x]%mod);
			}
			FMT(W,h[k],0);
		}
		for(int x=1;x<W;x+=2) F[x<<p]=h[popcnt[x]][x];
	}
	for(int i=0;i<G[0];i++) pw=pw*2%mod;
	for(int i=0;i<V;i++) add(ans,1ll*pw*F[i]%mod*phi[i+1]%mod);
	cout<<ans<<endl;
}
```
