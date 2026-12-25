推式子。

记操作序列为 $(a_1,a_2,\dots,a_m)$，树上路径 $(x,y)$ 上经过的**点的数量**为 $dis(x,y)$。

**拆贡献**。考虑第 $i$ 次操作 $a_i$，点 $j$ 的贡献。

$$\sum_{i=1}^m\sum_{a_i=1}^n\sum_{j=1}^n\sum_{w=0}^{\left\lfloor\frac{i-1}{dis(a_i,j)}\right\rfloor}\dfrac{(n-dis(i,j))^{i-dis(i,j)\cdot w-1}n^{m-i}(i-1)!}{(w!)^{dis(i,j)}(i-w\cdot dis(a_i,j)-1)!}$$

然后我们发现式子中只有 $dis(a_i,j)$ 有作用而 $a_i,j$ 没有，于是我们改为枚举 $d=dis(a_i,j)$。

记 $dis(x,y)=d$ 的 $(x,y)$ 对数为 $f_d$。

$d=n$ 的情况要单独拿出来，记为 $A$，否则可能出现 $0^0$ 的情况。剩余部分记为 $B$。

$$A=f_n\sum_{w=0}^{\left\lfloor\frac{m-1}n\right\rfloor}\dfrac{n^{m-i-1}i!}{(w!)^n(i-wn)!}$$

$$\begin{aligned}
B&=\sum_{i=1}^m\sum_{d=1}^{n-1}f_d\sum_{w=0}^{\left\lfloor\frac{i-1}d\right\rfloor}\dfrac{(n-d)^{i-dw-1}n^{m-i}(i-1)!}{(w!)^d(i-wd-1)!}
\\&=\sum_{i=0}^{m-1}\sum_{d=1}^{n-1}f_d\sum_{w=0}^{\left\lfloor\frac id\right\rfloor}\dfrac{(n-d)^{i-dw}n^{m-i-1}i!}{(w!)^d(i-wd)!}
\end{aligned}$$

:::info[直接枚举，复杂度 $O(nm^2\log m)$，55pts]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;
ll n,m,f[1005],fa[1005][12],de[1005];
vector<ll> e[1005];
void dfs(ll u,ll f){de[u]=de[f]+1;
	fa[u][0]=f;F(i,1,10)fa[u][i]=fa[fa[u][i-1]][i-1];
	for(ll v:e[u])if(v!=f)dfs(v,u);
}
ll LCA(ll u,ll v){
	if(de[u]<de[v])swap(u,v);
	for(ll i=10;i>=0;i--)if(de[fa[u][i]]>=de[v])u=fa[u][i];
	if(u==v)return u;
	for(ll i=10;i>=0;i--)if(fa[u][i]!=fa[v][i])u=fa[u][i],v=fa[v][i];
	return fa[u][0];
}
const ll A=1e5+5,_=1e9+7;
ll qp(ll a,ll b){a%=_;ll s=1;
	while(b){if(b&1)s=s*a%_;b>>=1,a=a*a%_;}return s;}
ll jc[A],ny[A];
int main(){cin>>n>>m;
	F(i,2,n){ll x,y;cin>>x>>y;e[x].push_back(y);e[y].push_back(x);}
	dfs(1,0);
	F(i,1,n)F(j,1,n)f[de[i]+de[j]-2*de[LCA(i,j)]+1]++;
	
	jc[0]=ny[0]=1;
	F(i,1,1e5)jc[i]=jc[i-1]*i%_,ny[i]=qp(jc[i],_-2); 
	ll ans=0;
	F(i,0,m-1){ll z=0;
		F(d,1,n){ll s=0;
			F(j,0,i/d)s=(s+qp(n-d,i-j*d)*qp(ny[j],d)%_*ny[i-j*d])%_;
			z=(z+f[d]*s)%_;
		}
		ans=(ans+qp(n,m-i-1)*z%_*jc[i])%_;
	}
	cout<<ans;return 0;
}
```
:::
然后我就不会做了。参考了一下 [这篇题解](https://www.luogu.com.cn/article/jkhgedbv)。

到了关键的一步，后面的式子中 $d,w$ 出现较多，先枚举 $d,w$：

$$B=\sum_{d=1}^nf_d\sum_{w=0}^{m-1}\sum_{i=wd}^{m-1}\dfrac{(n-d)^{i-dw}n^{m-i-1}i!}{(w!)^d(i-wd)!}$$

看似没有什么变化，我们把与 $i$ 无关的项提到前面去：

$$\begin{aligned}
B&=n^{m-1}\sum_{d=1}^{n-1}\sum_{w=0}^{m-1}\dfrac{f_d}{(w!)^d(n-d)^{dw}}\sum_{i=wd}^{m-1}\dfrac{(n-d)^ii!}{(i-wd)!n^i}
\\&=n^{m-1}\sum_{d=1}^{n-1}\sum_{w=0}^{m-1}\dfrac{f_d}{(w!)^d(n-d)^{dw}}\sum_{i=wd}^{m-1}{i\choose wd}(wd)!\dfrac{(n-d)^i}{n^i}
\\&=n^{m-1}\sum_{d=1}^{n-1}\sum_{w=0}^{m-1}\dfrac{f_d(wd)!}{(w!)^d(n-d)^{dw}}\sum_{i=wd}^{m-1}{i\choose wd}\left(\dfrac{n-d}n\right)^i
\end{aligned}$$

式子似乎没有什么地方可以优化了。我们尝试 $i$ 的部分能不能预处理。

记
$$g(x,y)=\sum_{i=x}^{m-1}{i\choose x}y^i,\quad(x\in\{0,1,\dots m-1\},\ y\in\left\{\dfrac 1n,\dfrac 2n,\dots\dfrac {n-1}n\right\})$$

那么

$$\begin{aligned}g(x,y)&=\sum_{i=x}^{m-1}\left({i-1\choose x}+{i-1\choose x-1}\right)y^i
\\&=\sum_{i=x}^{m-1}{i-1\choose x}y^i+\sum_{i=x}^{m-1}{i-1\choose x-1}y^i
\\&=y\sum_{i=x}^{m-1}{i-1\choose x}y^{i-1}+y\sum_{i=x}^{m-1}{i-1\choose x-1}y^{i-1}
\\&=y\sum_{i=x-1}^{m-2}{i\choose x}y^i+y\sum_{i=x-1}^{m-2}{i\choose x-1}y^i
\\&=y\left(g(x,y)-{m-1\choose x}y^{m-1}+g(x-1,y)-{m-1\choose x-1}y^{m-1}\right)
\\&=y\left(g(x,y)+g(x-1,y)-{m\choose x}y^{m-1}\right)
\end{aligned}$$

推到这里我们发现这个式子两边都有 $g(x,y)$。没事，我们可以解方程：

$$\begin{aligned}
g(x,y)&=y\left(g(x,y)+g(x-1,y)-{m\choose x}y^{m-1}\right)
\\(1-y)g(x,y)&=y\left(g(x-1,y)-{m\choose x}y^{m-1}\right)
\\g(x,y)&=\dfrac y{1-y}\left(g(x-1,y)-{m\choose x}y^{m-1}\right)
\end{aligned}$$

整理一下我我们就得到了递推式：

$$g(x,y)=\dfrac y{1-y}g(x-1,y)-\dfrac {y^m}{1-y}{m\choose x}$$

然后我们就可以对每种 $y$ 递推了。边界情况
$$g(0,y)=\sum_{i=0}^{m-1}y^i$$

于是

$$B=n^{m-1}\sum_{d=1}^{n-1}\sum_{w=0}^{m-1}\dfrac{f_d(wd)!}{(w!)^d(n-d)^{dw}}g\left(wd,\dfrac{n-d}n\right)$$

答案为 $A+B$。

然后就做完了，时间复杂度 $O(nm)$，空间复杂度 $O(m)$。
:::info[100pts 代码]
乘和除不要写错，这玩意调了一下午。
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;
ll n,m,f[1005],fa[1005][12],de[1005];
vector<ll> e[1005];
void dfs(ll u,ll f){de[u]=de[f]+1;
	fa[u][0]=f;F(i,1,10)fa[u][i]=fa[fa[u][i-1]][i-1];
	for(ll v:e[u])if(v!=f)dfs(v,u);
}
ll LCA(ll u,ll v){
	if(de[u]<de[v])swap(u,v);
	for(ll i=10;i>=0;i--)if(de[fa[u][i]]>=de[v])u=fa[u][i];
	if(u==v)return u;
	for(ll i=10;i>=0;i--)if(fa[u][i]!=fa[v][i])u=fa[u][i],v=fa[v][i];
	return fa[u][0];
}
const ll A=1e5+5,_=1e9+7;
ll qp(ll a,ll b){a%=_;ll s=1;
	while(b){if(b&1)s=s*a%_;b>>=1,a=a*a%_;}return s;}
ll jc[A],ny[A],g[A];
void out(ll x){
	if(x<1000){cout<<x<<' ';return;}
	if(x+1000>_){cout<<"-"<<_-x<<" ";return;}
	F(i,2,1000){
		ll y=x*i%_;
		if(y<1000){cout<<y<<"/"<<i<<" ";return;}
		if(y+1000>_){cout<<"-"<<_-y<<"/"<<i<<" ";return;}
	}cout<<x<<' ';
}
int main(){cin>>n>>m;
	F(i,2,n){ll x,y;cin>>x>>y;e[x].push_back(y);e[y].push_back(x);}
	dfs(1,0);
	F(i,1,n)F(j,1,n)f[de[i]+de[j]-2*de[LCA(i,j)]+1]++;
	
	jc[0]=ny[0]=1;
	F(i,1,1e5)jc[i]=jc[i-1]*i%_,ny[i]=qp(jc[i],_-2); 
	ll ans=0;
	F(d,1,n-1){
		g[0]=0;ll y=(n-d)*qp(n,_-2)%_,z=1;
		F(i,0,m-1)g[0]=(g[0]+z)%_,z=z*y%_;
		//现在z=y^m
		ll o=qp(1-y+_,_-2);
		F(i,1,m-1)g[i]=(g[i-1]*y-jc[m]*ny[i]%_*ny[m-i]%_*z%_+_)%_*o%_;
		
//		cout<<"\t"<<d<<"  ";out(y);cout<<"\t";
//		F(i,0,m)out(g[i]);cout<<"\n";
		
		ll s=0;
		F(w,0,m-1){if(w*d>=m)break;
			s=(s+jc[w*d]*qp(ny[w],d)%_*qp(n-d,d*w*(_-2))%_*g[w*d])%_;
		}
		ans=(ans+s*f[d])%_;
	}
	ans=ans*qp(n,m-1)%_;
	F(w,0,m-1){if(n*w>=m)break;
		ans=(ans+jc[n*w]%_*qp(n,m-n*w-1)%_*f[n]%_*qp(ny[w],n))%_;
	}
	cout<<ans;return 0;
}
```
:::
