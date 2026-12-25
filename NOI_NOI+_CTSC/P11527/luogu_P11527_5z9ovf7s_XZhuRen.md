# 前置知识

看到跳跃次数，想到倍增，发现要求动态，明显不可以。

然后发现可以用 [P3203 [HNOI2010] 弹飞绵羊](https://www.luogu.com.cn/problem/P3203)的方法维护。

做前最好知道势能 `set` 的用法，[P4145 上帝造题的七分钟 2 / 花神游历各国](https://www.luogu.com.cn/problem/P4145)。 

# 题解

观察数据范围，发现 $1≤a_{i}<998244353$，但是 $2≤c≤2.5×10^{5}$，$c$ 与 $n$ 是同级的，这提示我们每次筛出 $2.5×10^{5}$ 范围内的所有质数，对于一个 $\gcd(a_{i},i)$，只要维护 $i$ 的质因数就可以了。

容易发现质因数个数是 $\ln$ 级别的，实际代码中也不会超过 $7$。

一次跳跃的步数是 $\gcd(a_{i},i)$，容易发现 $i$ 的因子是不变的，也就是最大公因数取到 $i$ 就不会变化了。

所以套路地，用 `set` 维护对于每个因数，还有哪些元素乘上之后有变化。

用分块分别维护块内的数到块外的步数，价值和即可，注意另用开数列分块维护乘法标记，整块修改直接乘法标记，散块修改完 `rebuild()`。

将修改 $\gcd$ 视为散块修改，每次修改需要 $\mathcal{O}(\sqrt{n})$ 的时间，最多修改 $n \ln n$ 次。本题常数要求不高，时间复杂度取大为 $\mathcal{O}(n \sqrt{n}\ln n)$，块长为 $\sqrt{n}$ 即可通过。

# 代码


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
template<typename T>
void in(T &n){
    n=0;char c=getchar();bool flag=0;
    for(;c<'0'||c>'9';c=getchar()) if (c=='-') flag=1;
    for(;c>='0'&&c<='9';c=getchar()) (n*=10)+=(c^48);
    if (flag) n=-n;
}
int wlsk[45];int wltp;
template<typename T>
void out(T n,char c=0){
    if (n==0){putchar('0');if (c)putchar(c);return ;}
    if (n<0) putchar('-'),n=-n;
    while(n) wlsk[++wltp]=(n%10),n/=10;
    while(wltp) putchar(wlsk[wltp--]^48);
    if (c) putchar(c);
}
const int N=3e5+5;
const int M=2.5e5;
const int MAXS=505;
typedef long long ll1;
ll1 A[N];
const ll1 mod=998244353;
int n,q;
struct blocks{
	int l,r;
}b[MAXS];
ll1 tag[N];//乘法标记，表示整个区间乘法标记
int nxt[N];
ll1 step[N];
int tb=0;
int bel[N];
int S;
bool isp[N];
int p[N],sp=0;
int id[N];//每个质因子的编号
void euler(){//筛出
	isp[1]=0;
	for(int i=2;i<=M;i++){
		isp[i]=(isp[i]^1);
		if(isp[i])p[++sp]=i,id[i]=sp;
		for(int j=1,k=2;j<=sp&&i*k<=M;k=p[++j]){
			isp[i*k]=true;
			if(i%k==0)break;
		}
	}
}
//对每个i进行质因数分解(1<=i<=n)
//得到的必然是不超过log2(i)个数个质因子
int Primex(int x,int *C){
	int cnt=0;
	for(int i=2;i*i<=x;i++){
		if(x%i)continue;
		C[++cnt]=i;
		while(x%i==0)x/=i;
	}
	if(x>1){C[++cnt]=x;}
	return cnt;
}
int c[N][7];//每个数的分解质因数
int cntc[N][7];//每个数的质因数计数
int ac[N][7];//每个元素a[i]相对于当前的i取的一个最大公因数，以c[i]为基准
set<int>e[22050];//每个质因数有贡献的单位
int gcd[N];//nxt[i]i+gcd[i]

void init(){
	euler();
	for(int i=1;i<=M;i++){
		c[i][0]=Primex(i,c[i]);
		int tmpi;
		for(int j=1;j<=c[i][0];j++)c[i][j]=id[c[i][j]];
		for(int j=1;j<=c[i][0];j++){
			tmpi=i;
			while(tmpi%(p[c[i][j]])==0){
				tmpi/=p[c[i][j]],
				cntc[i][j]++;
			}
		}
	}//给每个数除除倍
	in(n),in(q);
	int ta;
	for(int i=1;i<=n;i++){
		in(A[i]);ta=A[i];
		for(int j=1;j<=c[i][0];j++){
			while(ta%(p[c[i][j]])==0){
				ta/=p[c[i][j]],
				ac[i][j]++;
			}
			ac[i][j]=min(ac[i][j],cntc[i][j]);
		}
	}
}
int GCD(int x){
	int res=1,tmp;
	for(int i=1;i<=c[x][0];i++){
		tmp=min(ac[x][i],cntc[x][i]);
		while(tmp--)res*=p[c[x][i]];
	}
	return res;
}
void rebuild(int o){
	int l=b[o].l,r=b[o].r;
	for(int i=r;i>=l;i--)A[i]=(A[i]*tag[o])%mod;
	tag[o]=1;
	for(int i=r;i>=l;i--){
		if(i+gcd[i]>r)step[i]=A[i],nxt[i]=i+gcd[i];//,cs[i]=1;
		else step[i]=(A[i]+step[i+gcd[i]])%mod,nxt[i]=nxt[i+gcd[i]];//cs[i]=cs[i+gcd[i]]+1;
	}
}
int count(int x){
	int ans=0;
	while(x<=n){
		(ans+=(step[x]*tag[bel[x]])%mod)%=mod;
		x=nxt[x];
	}
	return ans;
}
void init2(){
	S=sqrt(n);
	b[tb=0].l=-S-S;
	for(int i=1;i<=n;i++){
		if((b[tb].l+S-1)<i)b[++tb].l=i;
		b[tb].r=i;bel[i]=tb;
	}
	for(int i=1;i<=n;i++){
		gcd[i]=GCD(i);
		for(int j=1;j<=c[i][0];j++)
			if(ac[i][j]<cntc[i][j])e[c[i][j]].insert(i);
	}
	for(int i=1;i<=tb;i++){
		tag[i]=1;rebuild(i);
	}
}
set<int>::iterator pos,pos1,pos2;
int stk[N],top=0;
void modify(int P,int lt,int rt){
	pos1=e[P].lower_bound(lt);
	pos2=e[P].upper_bound(rt);
	if(pos1==pos2)return;
	top=0;int x;
	for(pos=pos1;pos!=pos2;pos++){
		x=*pos;
		int i=1;
		for(;i<=c[x][0];i++)if(c[x][i]==P)break;
		ac[x][i]++;
		gcd[x]=GCD(x);
		rebuild(bel[x]);
		if(ac[x][i]<cntc[x][i])stk[++top]=x;
	}
	e[P].erase(pos1,pos2);
	while(top)e[P].insert(stk[top--]);
}
void change(int lt,int rt,int x){
	int st=bel[lt],ed=bel[rt];
	for(int o=st;o<=ed;o++){
		int l=b[o].l,r=b[o].r;
		if(l>=lt&&r<=rt){//整块乘法
			tag[o]=(tag[o]*x)%mod;
		}else{
			for(int i=max(lt,l);i<=min(r,rt);i++){
				A[i]=(A[i]*x)%mod;
			}
			rebuild(o);
		}
	}
}
void work(){
	int op;
	int l,r;
	int x;
	int ans=0;
	while(q--){
		in(op);
		if(op==1){
			in(l),in(r),in(x);
			for(int i=1;i<=c[x][0];i++){
				for(int j=1;j<=cntc[x][i];j++)
				modify(c[x][i],l,r);
			}
			change(l,r,x);
		}else{
			in(x);ans=count(x);
			out(ans,'\n');
		}
	}
}
signed main(){
//	freopen("H.in","r",stdin);
	init();
	init2();
	work();
	return 0;
}
```
