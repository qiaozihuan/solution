有点牛了这个技巧。

首先你可以同余最短路做一下，大概就是首先不考虑第一个物品的贡献，然后计算其他物品的贡献。

讲解一下朴素的 DP 过程，我们记 $f_j$ 为当前体积 $V \bmod v_1=j$ 时，$W- w_1\frac{V-j}{v_1}$ 的最大值，转移可以使用 spfa 转移。但是你发现可能会有负环，也就是我们可以无限选取一个 $v_x$，减少 $v_1$ 来让 $f$ 变大，这是不好的。

发现在这种情况出现当且仅当 $\frac{c_x}{v_x}>\frac{c_1}{v_1}$，于是我们取一个 $\frac {c}{v}$ 最大的作为 $c_1,v_1$ 即可。

于是就是 $O(nv_1^2)$ 的，好像也能过。

但是我们可以使用神秘方法把 $v_1$ 优化掉。

我们分层转移，依次加入一个物品，发现在加入一个物品后，我们的转移形如若干个环，对于每个环，我们可以跑一遍最长路去处理，但是你显然在环上跑最长路可以在环上线性 DP，也就是题解区说的**转两圈**。

于是你时间复杂度就是 $O(nv_1)$ 的。包括[P2371](https://www.luogu.com.cn/problem/P2371)也可以这样做。

这个东西正确性不完全对，因为你有可能选择了负数个的 $v_1$，但是你发现，我们的最短路一定不会经过同一个点两次，因而最后 $f$ 所对应的体积 $V$ 一定小于 $v^2$，又因为询问的 $V$ 是 $10^{11}$ 级别的，必然不会存在我们说的不合法的情况。
::::info[code]
```
const int N=1e5+5;
const ll inf=1e17;
int n,q,T;
ll vb,cb,f[N];
void insert(ll v,ll c){
	for(int i=0;i<__gcd(v,vb);i++){
		int len=vb/__gcd(v,vb),j=i;
		for(int _=1;_<=2*len;_++){
			int nj=(j+v)%vb;
			chkmax(f[nj],f[j]+c-(j+v-nj)/vb*cb);
            j=nj;
		}
	}
}
ll _v[N],_c[N];
int main(){
	n=read(),q=read();
	memset(f,-0x3f,sizeof f);
	f[0]=0;
	int bp=1;
	for(int i=1;i<=n;i++)_v[i]=read(),_c[i]=read();
	for(int i=2;i<=n;i++)if(_v[i]*_c[bp]<_v[bp]*_c[i])bp=i;
	vb=_v[bp],cb=_c[bp];
	for(int i=1;i<=n;i++)if(i!=bp)insert(_v[i],_c[i]);
	while(q--){
		ll vq=read();
		if(f[vq%vb]<-inf)printf("-1\n");
		else printf("%lld\n",f[vq%vb]+(vq/vb)*cb);
	}
}
```
::::
