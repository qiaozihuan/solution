奶龙数学题，根本不需要生成函数。

把题目翻译成数学语言。称一个正整数序列 $c_1,c_2,\dots,c_k$ 是合法的，当且仅当，在 $k<n$ 时 $\sum_{i=1}^k c_i=m$，在 $k=n$ 时 $\sum_{i=1}^kc_i\le m$。分别对应回合耗尽以及过完 $n$ 回合。一个序列的权值为 $\prod _{i=1}^k a_ic_i$，对应了每一回合爬的层数的选法。题目相当于要求所有合法正整数序列的权值和。

枚举 $k$。发现 $a$ 其实没有什么用，可以把它提出来，枚举 $k$ 后把这个贡献乘上 $pre_k=\prod _{i=1}^k a_i$，转化为 $a_i=1$ 的情况。

当 $k<n$ 时，首先要把 $m$ 点能量分到 $k$ 个 $c$ 中，可以看成把长度为 $m$ 的序列分成 $k$ 大段，每一大段非空；接着要算上选每一回合爬的层数的选法，可以看成对于每个大段选一个非空前缀，这样把每个大段分成一个非空段（爬的层数）和一个可空段（没爬的层数）。整体来看，就相当于把长度为 $m$ 的序列分成 $k$ 个非空段和 $k$ 个可空段，插板法一下可以求出贡献为 $pre_k\times {m+k-1\choose 2k-1}$。

当 $k=n$ 时，由于能量不必要用完，在分成 $k$ 个大段的基础上在最后再多分出一个可空段，表示没有使用的能量，总共有 $n$ 个非空段和 $n+1$ 个可空段，贡献为 $pre_n\times {m+n\choose 2n}$。

${n\choose m}=\frac{n^{\underline m}}{m!}$，由于 $n$ 很大而 $m$ 不大，因此分母可以直接预处理阶乘，分子相当于求一个区间的数的乘积，可以用前缀积维护。注意可能遇到乘 $0$ 的情况，因此要额外记录一下乘了几个 $0$。时间复杂度 $\mathcal O(n)$。

::::info[代码]
```cpp
struct val {
	int v,c;
	val(int _v,int _c):v(_v),c(_c){}
	val():v(1),c(0){}
	friend val operator * (const val &a,const val &b) {
		return val((ull)a.v*b.v%moder,a.c+b.c); }
	friend val operator * (const int &b,const val &a) {
		return b?val((ull)a.v*b%moder,a.c):val(a.v,a.c+1);
	}
	int real() { return c==0?v:0; }
} fact[N+N]={},finv[N+N]={};
ll n,m,st; int a[N]={},pre[N]={},ft[N+N]={},fv[N+N]={};
int C(ll n,ll m) {
	if(n<0||m<0||n<m) return 0;
	int ans=1,tmp=1; ull i;
	for(i=0;i<m;++i)
		ans=(n-i)%moder*ans%moder,tmp=(ull)tmp*(i+1)%moder;
	return (ull)ans*kuai(tmp,moder-2)%moder;
}
int main()
{
	// usefile("tower");
	int ans=1; ull i;
	read(n,m);
	for(i=pre[0]=1;i<=n;++i) {
		read(a[i]);
		pre[i]=(ull)pre[i-1]*a[i]%moder;
	}
	ans=(ull)pre[n]*C(m+n,n+n)%moder;
	st=max(0ll,m-n);
	for(i=st+1;i<=m+n;++i) fact[i-st]=i%moder*fact[i-st-1];
	finv[m+n-st]=val(kuai(fact[m+n-st].v,moder-2),-fact[m+n-st].c);
	for(i=m+n-1;i>st;--i) finv[i-st]=(i+1)%moder*finv[i-st+1];
	ft[0]=fv[0]=1;
	for(i=1;i<=n+n;++i) ft[i]=(ull)ft[i-1]*i%moder;
	fv[n+n]=kuai(ft[n+n],moder-2);
	for(i=n+n-1;i;--i) fv[i]=(ull)fv[i+1]*(i+1)%moder;
	for(i=1;i<n;++i)
		ans=(ans+(ull)pre[i]*fv[i+i-1]%moder*(fact[m+i-1-st]*finv[m-i-st]).real())%moder;
	printf("%d\n",ans);
	return 0;
}
```
::::
