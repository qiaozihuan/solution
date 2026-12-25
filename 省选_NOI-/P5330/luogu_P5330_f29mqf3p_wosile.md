P5330 【模板】**瞪眼**

前几天模拟赛做到了这题的加强版，$P,Q \le 3000$ 的暴力分给到了 90pts，我场切很开心但是没什么用。

很明显，对于 $x \equiv x'\pmod{\text{lcm}(P,Q)}$，$x $ 和 $x'$ 的余数情况是一样的。所以以 $\text{lcm}(P,Q)$ 为一个周期，考虑周期内的情况即可。

既然有部分分就给点排面，先对着 $P,Q$ 互质的情况*瞪眼*。比如 $P=3,\,Q=5$。

|$x$| $0$| $1$| $2$| $3$| $4$| $5$| $6$| $7$| $8$| $9$|$10$|$11$|$12$|$13$|$14$|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|$x \bmod 3$|$0$|$1$|$2$|$0$|$1$|$2$|$0$|$1$|$2$|$0$|$1$|$2$|$0$|$1$|$2$|
|$x \bmod 5$|$0$|$1$|$2$|$3$|$4$|$0$|$1$|$2$|$3$|$4$|$0$|$1$|$2$|$3$|$4$|

很明显，每一种 $x \bmod P$ 的值（即 $[0,P)$ 中的数）都出现了 $Q$ 次，并且这 $Q$ 次出现对应每种 $x \bmod Q$ 的值各一次。

对于一个整周期，由于每一种 $(x \bmod P,x \bmod Q)$ 都恰好出现一次，答案就是 $nm$。

如果 $(P,Q)$ 不互质，情况没有这么简单，但也差不多，我们继续*瞪眼*。比如 $P=4,\,Q=6$。

|$x$|$0$|$1$|$2$|$3$|$4$|$5$|$6$|$7$|$8$|$9$|$10$|$11$|
|-|-|-|-|-|-|-|-|-|-|-|-|-|
|$x \bmod 4$|$0$|$1$|$2$|$3$|$0$|$1$|$2$|$3$|$0$|$1$|$2$|$3$|
|$x \bmod 6$|$0$|$1$|$2$|$3$|$4$|$5$|$0$|$1$|$2$|$3$|$4$|$5$|

观察 $x \bmod 4$ 的每个值对应的 $x \bmod 6$ 的值，发现有的是 $\{0,4,2,0,4,2,\dots\}$，有的是 $\{1,3,5,1,3,5,\dots\}$。进一步*瞪眼*或者推导可以发现，对应的 $x \bmod 6$ 的值到底是哪一种，与 $x \bmod \gcd(P,Q)$ 有关。

具体来讲，$x \bmod \gcd(P,Q)=r$ 时，该 $x \bmod P$ 类对应的 $x \bmod Q$ 的值构成的集合就是 $\{0 \le x <Q \;|\;x \bmod \gcd(P,Q)=r\}$，因为考虑 $Pk+c$ 和 $P(k+1)+c$ 两个数，从一个到下一个 $x \bmod P$ 相等的数需要增加 $P$，从而 $x \bmod Q$ 就可以且只能取遍 $x  \bmod \gcd(P,Q)$ 相等的值了。

在一个整周期内，$x \bmod P=r$ 的数出现了 $\dfrac{\text{lcm}(P,Q)}{P}=\dfrac{Q}{\gcd(P,Q)}$ 次，刚好遍历 $\{0 \le x <Q \;|\;x \bmod \gcd(P,Q)=r\}$。计算整周期的答案时，我们只需要先预处理每一种 $\{0 \le x <Q \;|\;x \bmod \gcd(P,Q)=r\}$ 有多少个 $x \bmod Q \in B$，再对于每一个 $x \bmod P \in A$，加上对应集合的答案即可。

整周期我们只要知道 $\{0 \le x <Q \;|\;x \bmod \gcd(P,Q)=r\}$ 被整个遍历了一遍，但是余下的部分就不能这么考虑了，我们需要知道这个集合中的数的访问顺序。

在上面的例子中，$x \bmod P=0$ 的访问顺序是 $\{0,4,2\}$，而 $x \bmod P=2$ 的访问顺序是 $\{2,4,0\}$。*瞪眼*可得，对于一类 $x \bmod P=r$ 而言，访问顺序 $o$ 满足 $o_1=r \bmod Q,\,o_i=(o_{i-1}+P)\bmod Q$，而 $\{0 \le x <Q \;|\;x \bmod \gcd(P,Q)=r\}$ 实际上是一个 $o$ 构成的环。对于一个整周期而言，只需要整个环的答案，对于非整周期，就需要求环其中一段的和，把所有环求出来用前缀和处理即可。最后仍然是枚举 $x \bmod P \in A$，加上对应集合的答案。

时间复杂度是 $O(P+Q)$。

其实这题思维量没有看起来那么大，正常的思考过程完全没有一点式子，*瞪眼*就行，只是我的题解写的比较抽象。

写起来稍微有一点细节。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int n,m,p,q;
ll T;
int a[1000005],b[1000005];
int pre[1000005],pos[1000005];
vector<int>v[1000005];
int main(){
	scanf("%d%d%d%d",&n,&m,&p,&q);
	scanf("%lld",&T);
	ll g=__gcd(n,m);
	ll l=1LL*n*m/g;
	for(int i=1;i<=p;i++){
		int x;
		scanf("%d",&x);
		a[x]=1;
	}
	for(int i=1;i<=q;i++){
		int x;
		scanf("%d",&x);
		b[x]=1;
	}
	ll z=T/l;
	for(int i=0;i<g;i++){
		for(int tmp=i,cnt=0,lst=m;cnt<m/g;lst=tmp,tmp=(tmp+n)%m,cnt++){
			//求环
			pre[tmp]=pre[lst]+b[tmp];
			v[i].push_back(tmp);
			pos[tmp]=cnt;
		}
	}
	ll ans=0;
	for(int i=0;i<n;i++)if(a[i]==1)ans+=pre[v[i%g][m/g-1]];
	ans*=z;
	T-=z*l;
	for(int i=0;i<n;i++)if(a[i]==1){
		int len=T/n+(i<T%n?1:0);
		if(!len)continue;
		int qwq=i%g;//对应集合
		int pl=(pos[i%m]+m/g-1)%(m/g);
		int pr=(pl+len)%(m/g);
		if(pl<pr)ans+=pre[v[qwq][pr]]-pre[v[qwq][pl]];
		else ans+=pre[v[qwq][pr]]+pre[v[qwq][m/g-1]]-pre[v[qwq][pl]];
	}
	printf("%lld",ans);
	return 0;
}

```
