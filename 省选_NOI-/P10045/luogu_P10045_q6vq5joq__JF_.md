[P10045 [CCPC 2023 北京市赛] 线段树 ](https://www.luogu.com.cn/problem/P10045)

我是分块入门选手，所以我用分块写了这个题。尽可能呈现以下我的思考过程。

维护连乘？困难。应该是往推柿子的方法靠一靠。

考虑整块我们怎么做，不妨按照惯性想我们维护一个 $lzy$ 表示加了多少数到这个块上。

比如说当前块是 $\{x,y,z\}$，加上了 $p$，那么当前块的乘积表示成 $(x+p)\times (y+p) \times (z+p)$。

简单展开，是 $xyz+xyp+xpz+xpp+pyz+pyp+ppz+ppp$。

如果我用这样的方式表示，我们不难想到，展开式的每一项其实就是在一个 $()$ 中任选一项拼起来对吧。

所以我们把当前块里面的数和加上的数（标记）分开考虑。假设我们写成下面这张图的形式;

![](https://cdn.luogu.com.cn/upload/image_hosting/izjv2ti4.png)

红色 $p$ 是系数，$x,y,z$ 是块内的数。

我们显然有，如果选了 $a$ 个块内的数，那么我们就一定选了 $siz-a$ 个系数 $p$ 对吧。 

我们专心考虑这个黑色部分。

好的，那么我们现在的一个子问题是，我要求在块内选 $[1,siz]$ 个数，他们的乘积之和是多少。

~~其实这里我在想的时候的做法要用除法，是假的，~~ 这里直接讲正解，是递推。

考虑 $f_{i,j}$ 表示前 $i$ 个数里面**选** $j$ 个数的答案。

显然有：

$$f_{i,j}=f_{i-1,j}+f_{i-1,j-1}\times a_i$$

但是，注意到如果我们这样去重构块的话时间是 $O(n)$ 的承受不了。

~~然后这里我也没观察出来~~，注意到加上的数都是偶数，即 $p$ 是**偶数**，说明，当我的部分超过 $20$ 个的时候（从右往左），都是没有意义的（因为这个系数取模就是 $0$了）。

所以这时候我们只用 $\sqrt n\times 20$ 的时间去重构这个块。

那么注意你选了 $a$ 个系数，你就要选 $siz-a$ 个块内的数，所以要设成 $f_{i,j}$ 表示前 $i$ 个**不选** $j$ 个的答案。

这样才能保证 $j$ 这一维范围是 $20$。

有：

$$f_{i,j}=f_{i-1,j-1}+f_{i-1,j}\times a_i$$


具体的，这时候我们选的是 $i-j$ 个，这下应该这个方程就不难理解了吧。

具体实现的时候 $i$ 这维用倒序枚举就能够滚掉。

然后就正常分块就做完了。其实也不用卡常，加个快读就擦着过去了，懒。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N =4e5+10;
const long long mod=(1<<20);
#define int long long 
int n,lzy[N],tot,a[N],pos[N],q,U[640][640],T[640][640],Ex[640][640],l[N],r[N];
inline int read(){
	char c; c=getchar(); int sum=0;
	while(c<'0'||c>'9')	c=getchar();
	while(c>='0'&&c<='9')	sum=sum*10+(c-'0'),c=getchar();
	return sum;
}
void CG(int x){
	for(int i=1;i<=20;i++)	T[x][i]=0; 
	T[x][0]=1;
	for(int i=l[x];i<=r[x];i++)	
		for(int j=20;j>=0;j--){
			if(j!=0)	T[x][j]=((T[x][j]%mod*a[i]%mod)%mod+T[x][j-1])%mod;
			else	T[x][j]=(T[x][j]%mod*a[i]%mod)%mod;
		}
}
void Devide(){
	int len=sqrt(n),tot=n/len; if(len*len!=n)	tot++;
	for(int i=1;i<=tot;i++)	l[i]=(i-1)*len+1,r[i]=l[i]+len-1;
	r[tot]=n;
	for(int i=1;i<=tot;i++)	for(int j=l[i];j<=r[i];j++)	pos[j]=i;
	for(int i=1;i<=tot;i++)	CG(i);
//	cout<<"check"<<' '<<T[1][10]<<endl;
}
void update(int L,int R,int x){
	if(pos[L]==pos[R]){
		for(int i=L;i<=R;i++)	a[i]+=x,a[i]%=mod;
		CG(pos[L]);
		return ;
	}
	for(int i=L;i<=r[pos[L]];i++)	a[i]+=x,a[i]%=mod; CG(pos[L]);
	for(int i=l[pos[R]];i<=R;i++)	a[i]+=x,a[i]%=mod; CG(pos[R]);
	for(int i=pos[L]+1;i<=pos[R]-1;i++)	lzy[i]+=x,lzy[i]%=mod;
}
int Query(int L,int R){
	int ans=1;
	if(pos[L]==pos[R]){
		for(int i=L;i<=R;i++)	ans*=(a[i]+lzy[pos[L]])%mod,ans%=mod;
		return ans;
	}
	for(int i=L;i<=r[pos[L]];i++)	ans*=(a[i]+lzy[pos[L]])%mod,ans%=mod;
	for(int i=l[pos[R]];i<=R;i++)	ans*=(a[i]+lzy[pos[R]])%mod,ans%=mod;
	for(int i=pos[L]+1;i<=pos[R]-1;i++){
		int Sum=0,prs=20;
		int lst=min(prs,r[i]-l[i]+1);
		for(int j=1,p=0;p<=lst;p++,j=(j%mod*lzy[i]%mod)%mod)	Sum+=T[i][p]*j,Sum%=mod; // i block p jieduan 
		ans=ans*Sum; ans%=mod;	
	}
	return ans;
}
signed main(){
//	freopen("1.in","r",stdin); 
	n=read(),q=read();
	for(int i=1;i<=n;i++)	a[i]=read();
	Devide();
	while(q--){
		int op,l,r,x;
		op=read(),l=read(),r=read();
		if(op==1)	x=read(),update(l,r,x);
		else printf("%lld\n",Query(l,r));
	}
	return 0;
}
```
