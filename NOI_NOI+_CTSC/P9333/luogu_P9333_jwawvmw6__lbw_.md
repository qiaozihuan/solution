# Preface

现有那篇题解有点抽象，但是他居然是对的。

我来个我想的 $\mathcal{O}(m^22^m+nm)$ 的做法，其实这个东西用来做这个题有点太复杂了。

# Part 1

我们设 $p=n/2$ 下取整，问题实际上就是每个提案删掉 chairperson 和 deputy chairperson 的贡献是否还 $\geq p$。

然后设提案初始通过人数为 $s_i$，先将 $s_i<p$ 的和 $s_i>p+1$ 的删去，因为这些提案的通过状态已经确定。

然后我们设 $rS_i$ 表示第 $i$ 个人通过的提案的状态压缩，考虑先枚举 chairperson，然后又会使一些提案的状态确定，最后剩下来的提案如果 deputy chairperson 通过则最后贡献是 $0$，我们设剩下来的提案的状态压缩为 $qS_i$。

问题至此转化为求 $\forall i\max_{j\not=i}|qS_i\& rS_j|$，暴力求解可得 $m^2$ 的做法。

# Part 2 for 78pts

我们考虑如何求这个东西，枚举 $qS_i\& rS_j=S$，可以先对 $qS$ 做高维前缀或得到 $S$，然后在值为 $1$ 的位置将值置为 $\textsf{popcount}(S)$，再做一遍高维后缀 max。

但这样漏掉了 $j\not=i$ 的限制。

此时做一次计算复杂度为 $\mathcal{O}(m2^m)$，无法缺 1 分治。

于是我们考虑分块，计算整块对单点的贡献与块间贡献。

设块长为 $B$，时间复杂度 $\mathcal{O}(nB+m2^m\dfrac{n}B)$，取 $B=\sqrt{m2^m}$ 得到最优时间复杂度 $\mathcal{O}(n\sqrt{m2^m})$。

# Part 2 for 100pts

显然，这种方法已经考虑到头了。

但是我们发现答案其实一定是 $\leq m$ 的，又因为我们不好扣除 $i$ 自己的贡献，于是将算 $\max$ 转为算方案。

我们照着上面的流程算一遍方案，但是发现会算重，因为高维前缀和时不仅仅计算了 $S$，还有 $S$ 的子集，怎么办呢？

考虑容斥。

我们先详细的阐述一遍上述流程，先将 $qS$ 的集合幂级数记作 $f$，高维前缀和得到 $S$，然后加上一位占位符，做高维后缀和得到 $g_{p,S}$。

接下来我们分析若原来的 $S$ 答案为 $f$，现在答案为 $g$，$f$ 和 $g$ 的关系。

$g_i$ 一定由 $j\geq i$ 的 $f_j$ 得到，容易发现其实是在 $j$ 位里任选 $i$ 位出来做，也就是说：

$$g_i=\sum\limits_{j=i}^n f_j \binom{j}{i}$$

二项式反演得：

$$f_i=\sum\limits_{j=i}^n g_j (-1)^{j-i}\binom{j}{i}$$

于是我们成功得出了方案数数组，扣除当前位的贡献后枚举答案判断 $f_i$ 是否大于 $0$ 即可。

这个做法可以扩展到有多个位置不选的情况。

时间复杂度 $\mathcal{O}(m^22^m+nm)$。

注意开 unsigned long long 以避免取模。

```cpp
#define ull unsigned long long
#define mem(x,val)memset(x,val,sizeof x)
#define D(i,j,n)for(register int i=j;i>=n;i--)
#define E(i,now)for(register int i=first[now];i;i=e[i].nxt)
#define F(i,j,n)for(register int i=j;i<=n;i++)
#define DL(i,j,n)for(register ll i=j;i>=n;i--)
#define EL(i,now)for(register ll i=first[now];i;i=e[i].nxt)
#define FL(i,j,n)for(register ll i=j;i<=n;i++)
ll read(){
	ll ans=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9')ans=ans*10+c-'0',c=getchar();
	return ans*f;
}
mt19937 rnd(her1);
const int maxn = 3e5+5;
ll n,m,s[25],ans[maxn],T;
ll rS[maxn],bit[1<<20],qS[maxn];
bool _233[maxn][25],val[maxn][25];
ull f[1<<20],C[25][25],g[25][1<<20];
IV cadd(ll&x,ll val){x=(x+val)%cht;}
IV cmax(ll&x,ll val){x<val?x=val,0:0;}
ll w[maxn],wl[maxn],wr[maxn],orz[maxn];
IV print(ll S,char c=' '){F(i,0,m-1)putchar((S>>i&1)+'0');putchar(c);}
int main(){
	n=read();m=read();C[0][0]=1;
	F(i,1,n)F(j,0,m-1)_233[i][j]=read(),s[j]+=_233[i][j];
	F(i,0,20){C[i][0]=C[i][i]=1;F(j,1,i-1)C[i][j]=C[i-1][j]+C[i-1][j-1];}
	ll p=n/2,tt=0;
	F(j,0,m-1){
		if(s[j]<p)continue;if(s[j]>=p+2){T++;continue;}
		F(i,1,n)val[i][tt]=_233[i][j];s[tt++]=s[j];
	}
	m=tt;
	F(i,1,n)F(j,0,m-1)if(!val[i][j])rS[i]|=(1<<j);
	ll S=(1<<m)-1;F(s,1,S)bit[s]=bit[s>>1]+(s&1);
	F(i,1,n){
		ans[i]=T;
		F(j,0,m-1){
			if(s[j]==p&&val[i][j]);
			else if(s[j]==p+1&&!val[i][j])ans[i]++;
			else qS[i]|=(1<<j);
		}
	}
	F(i,1,n)f[rS[i]]++;
	F(i,0,m-1)F(s,0,S)if(!(s>>i&1))f[s]+=f[s^(1<<i)];

	F(s,0,S)g[bit[s]][s]+=f[s];
	F(p,0,m)F(i,0,m-1)F(s,0,S)if(s>>i&1)g[p][s]+=g[p][s^(1<<i)];
	F(s,0,S)F(p,0,m-1){
		F(k,p+1,m)g[p][s]+=((k-p&1)?-1:1)*C[k][p]*g[k][s];
	}
	F(i,1,n){
		g[bit[qS[i]&rS[i]]][qS[i]]--;
		D(j,m,0)if(g[j][qS[i]]){orz[i]=j;break;}
		g[bit[qS[i]&rS[i]]][qS[i]]++;
	}
	F(i,1,n)printf("%lld\n",orz[i]+ans[i]);
	return 0;
}
```
