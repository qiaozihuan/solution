奶题，**但是不好写**。

读题，题目让我们求的是 ${\large \frac{1}{2}  \sum_{u \in road(x,y)} dis(u,y)\cdot (dis(u,y)-1)\cdot w_{u} }$。

由于路径可以拆成 $x-lca(x,y),lca(x,y)-y$ 的形式，所以改写为两部分：

记 $D=dep_{y},T=-2dep_{lca(x,y)}+dep_{y}$。

且以路径上任何的 $dep_{u}$ 简写为 $d$，$w_{u}$ 简写为 $w$。

${res_{u - lca}= \large (\sum{w})\cdot (D\cdot D+D)+(\sum{w\cdot d^{2}})+(\sum{w\cdot d})\cdot (-2D-1)}$

${res_{lca - v}= \large (\sum{w})\cdot (T\cdot T + T)+(\sum{w\cdot d^{2}})+(\sum{w\cdot d})\cdot (2T+1)}$

所以这个值除了本次询问的常数，只需要知道三个信息，即 $\sum{w_{u}},\sum{w_{u}\cdot dep_{u},\sum{w_{u}\cdot {dep_{u}}^{2}}}$。

因为树的形状不变，每个节点的 $dep$ 也不变，发现加减 $w_{u}$ 的时候，这三个值和 $u$ 成线性关系变化，所以直接大力树剖维护即可。

复杂度 $\mathcal{O}(n\log_{2}n)$，容易发现这样写常数略大。

所以这样优化：

首先要标记永久化。

类比历史线段树的方法，在每次修改的时候记录当前节点所最后更新的版本。

我们每个版本会有 $\mathcal{O}(\log_{2}n)$ 次更新，记录这个可以减小大量空间常数，对于同一版本只要直接覆盖即可，不用新建节点。

我写的线段树部分把答案打包成 `struct` 了，方便询问。

以下是线段树部分代码，全代码就不放了。

注意 `pushup()` 的时候不要忘了加上当前标记的贡献。

这样比较容易写，不用每条链单开一棵树，且提交后空间也只有 $392MB$，不用卡空间，应该还算优秀。


```cpp
struct Data{
	ll1 sumw,sumwd,sumwd2;
	ll1 len,sumd,sumd2;
	Data operator *(const Data dt)const{
		Data d3;
		d3.sumw=(sumw+dt.sumw)%mod;
		d3.sumwd=(sumwd+dt.sumwd)%mod;
		d3.sumwd2=(sumwd2+dt.sumwd2)%mod;
		d3.len=len+dt.len;
		d3.sumd=(sumd+dt.sumd)%mod;
		d3.sumd2=(sumd2+dt.sumd2)%mod;
		return d3;
	}
	void operator +=(const ll1 x){
		(sumw+=x*len%mod)%=mod;
		(sumwd+=x*sumd%mod)%=mod;
		(sumwd2+=x*sumd2%mod)%=mod;
	}
	void operator *=(const Data dt){
		(sumw+=dt.sumw)%=mod,
		(sumwd+=dt.sumwd)%=mod,
		(sumwd2+=dt.sumwd2)%=mod,
		len+=dt.len;
		(sumd+=dt.sumd)%=mod,
		(sumd2+=dt.sumd2)%=mod;
	}
};
namespace xds{
	Data Res[N*200];
	ll1 adt[N*200];
	int nowv[N*200];
	int lson[N*200],rson[N*200];
	int totn=0;
	#define ls lson[o]
	#define rs rson[o]
	#define mid ((l+r)>>1)
	void pushup(int o){Res[o]=Res[ls]*Res[rs];Res[o]+=adt[o];}
	int build(int l,int r){
		int o=++totn;
		Res[o]=(Data){0,0,0,0,0,0};
		lson[o]=rson[o]=adt[o]=nowv[o]=0;
		if(l==r){
			int i=dfns[l];
			Res[o]=(Data){a[i],1ll*a[i]*d[i]%mod,1ll*a[i]*d[i]%mod*d[i]%mod,1,d[i],1ll*d[i]*d[i]%mod};
			return o;
		}
		ls=build(l,mid);rs=build(mid+1,r);
		pushup(o);
		return o;
	}
	int modify(int R,int lt,int rt,int l,int r,ll1 x,int version){
		int o=version==nowv[R]?R:++totn;//同版本不用新建（卡空间用）
		Res[o]=Res[R];lson[o]=lson[R],rson[o]=rson[R];
		adt[o]=adt[R];nowv[o]=version;//版本号
		if(l>=lt&&r<=rt){
			Res[o]+=x;(adt[o]+=x)%=mod;
			return o;
		}
		if(lt<=mid)ls=modify(ls,lt,rt,l,mid,x,version);
		if(rt>mid)rs=modify(rs,lt,rt,mid+1,r,x,version);
		pushup(o);
		return o;
	}
	Data query(int o,int lt,int rt,int l,int r){
		if(l>=lt&&r<=rt)return Res[o];
		Data res=(Data){0,0,0,0,0,0};
		if(lt<=mid)res*=query(ls,lt,rt,l,mid);
		if(rt>mid)res*=query(rs,lt,rt,mid+1,r);
		if(adt[o])res+=adt[o];
		return res;
	}
}
```
