考虑放宽限制，对一个询问 $(I,R)$，求出所有符合以下要求的 $R(s[1:j])$ 的数量（这里 $R(s)$ 就是题目中所说的翻转字符串 $s$ 的结果）：

- $j\in[I,I+2R-1]$
- $j$ 和 $I$ 奇偶性不同
- $s[I:n]$ 的字典序小于 $R(s[1:j])$

这一切都是为了将原题中的 $s[I: I+l-1]$ 字典序小于 $R(s[I+l: I+2l-1])$ 这一限制条件转化成后缀的字典序小于前缀的字典序这种限制条件。当然，放宽限制就意味着会有不合法的情况被考虑。接下来我们分别分析如何求出放宽限制后的答案和如何计算不合法的情况个数。

对于如何求出放宽限制后的答案，我们考虑用 SA 求出所有前缀和后缀的字典序排序。具体的，我们定义串 $t=s+\texttt{0}+R(s)$，也就是将 $s$ 串和 $s$ 的反串拼接起来，中间加入 `0` 这一分隔符，这样我们对 $t$ 求 SA，就可以求出所有前缀和后缀的字典序排序了。接下来我们从大到小枚举所有前缀后缀，如果枚举到的是前缀 $s[1:j]$，就在树状数组的 $j$ 位置加 $1$，如果枚举到的是后缀，就在树状数组的 $[I,I+2R-1]$ 这一范围内求和即可。另外注意的是要开两个树状数组来处理奇偶性不同这一限制条件。

对于如何计算不合法的情况，我们考虑什么情况下不合法。容易发现只有一种情况会导致不合法：

![](https://cdn.luogu.com.cn/upload/image_hosting/cpi32du4.png)

这里，红色的部分是一个极大偶回文串，蓝色是一个后缀，绿色是一个前缀，蓝色和绿色相交的部分位于红色回文串的中心，因此相交部分也是一个偶回文串，在原题中这两者的字典序应当相等，不应当计入答案。但是在这里，红色回文串左边的字符如果大于右边的字符，则上面放宽限制后的答案就会包含这一情况，因此这种情况是我们需要剔除的。

我们用 Manacher 算法求出所有极大偶回文串，对于每个回文串 $[L,R]$，求出 $mid=(L+R-1)/2$，则一个询问 $(I,R)$ 会在这个回文串中出现上述的不合法情况当且仅当：
$$
\begin{cases}
I\in[L,mid]\\
I+R\in[mid+1,n]
\end{cases}
$$
容易发现这是一个二维偏序问题，相当于问点 $(I,I+R)$ 会被多少个 $x$ 范围为 $[L,mid]$，$y$ 范围为 $[mid+1,n]$ 的矩形包含。我们只要用扫描线就可以解决这一问题。

至此我们已经成功解决了本题。

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int Tid,T,n,Q;
char s[N];
struct Query{int I,R,Id,Ans;}query[N];
vector<int> pos_query[N];
vector<pair<int,int>> add_matrix[N];
namespace SA{
	char s[N<<1];
	int n,m,sa[N<<1],rk[N<<1],A[N<<1],B[N<<1];
	void qsort(int *p,int n,int *w){
		vector<int> cnt(m+1),q(n+1);
		for(int i=1;i<=n;i++)	cnt[w[q[i]=p[i]]]++;
		for(int i=1;i<=m;i++)	cnt[i]+=cnt[i-1];
		for(int i=n;i>=1;i--)	p[cnt[w[q[i]]]--]=q[i];
	}
	void getrk(){
		for(int i=1;i<=n;i++)
			rk[sa[i]]=A[sa[i]]==A[sa[i-1]]&&B[sa[i]]==B[sa[i-1]]?rk[sa[i-1]]:i;
	}
	void getsa(){
		for(int i=1;i<=::n;i++)	s[i]=::s[i];
		s[::n+1]='0';
		for(int i=::n+2,j=::n;j>=1;j--,i++)	s[i]=::s[j];
		n=::n*2+1,m=max(n,128);
		for(int i=1;i<=n;i++)	sa[i]=i,A[i]=s[i],B[i]=0;
		qsort(sa,n,A),getrk();
		for(int l=1;l<n;l<<=1){
			for(int i=1;i<=n;i++)   A[i]=rk[i],B[i]=i+l<=n?rk[i+l]:0;
			qsort(sa,n,B),qsort(sa,n,A),getrk();
		}
	}
}
namespace Manacher{
	int n,d[N];
	char s[N];
	void manacher(){
		for(int i=1;i<=::n;i++)	s[i*2-1]='#',s[i*2]=::s[i];
		n=::n*2+1,s[n]='#';
		for(int i=0;i<=n;i++)	d[i]=0;
		for(int i=1,l=0,r=0;i<=n;i++){
			d[i]=i<=r?min(d[l+r-i],r-i+1):1;
			while(i-d[i]>=1&&i+d[i]<=n&&s[i-d[i]]==s[i+d[i]])	d[i]++;
			if(i+d[i]-1>r)  r=i+d[i]-1,l=i-d[i]+1;
		}
	}
}
class BIT{
public:
	int c[N];
	BIT(){
		memset(c,0,sizeof c);
	}
	void add(int x,int y){
		for(;x<=n;x+=x&-x)	c[x]+=y;
	}
	int _ask(int x){
		int ret=0;
		for(;x;x-=x&-x)	ret+=c[x];
		return ret;
	}
	int ask(int l,int r){
		return _ask(r)-_ask(l-1);
	}
};
void solve1(){
	for(int i=1;i<=Q;i++)	pos_query[query[i].I].push_back(i);
	SA::getsa();
	BIT bit[2];
	for(int i=n*2+1;i>=1;i--){
		int x=SA::sa[i];
		if(x<=n){
			for(int Id:pos_query[x])	query[Id].Ans=bit[1^(x&1)].ask(x,min(x+2*query[Id].R-1,n));
		}
		else if(x>n+1){
			x=2*n+2-x;
			bit[x&1].add(x,1);
		}
	}
}
void solve2(){
	Manacher::manacher();
	for(int i=1,j=0;i<=n*2+1;i+=2,j++){
		int L=j-(Manacher::d[i]-1)/2+1,R=j+(Manacher::d[i]-1)/2,Mid=(L+R)/2;
		if(s[L-1]>s[R+1])	add_matrix[L].push_back({Mid+1,1}),add_matrix[Mid+1].push_back({Mid+1,-1});
	}
	sort(query+1,query+Q+1,[&](const Query &x,const Query &y){return x.I<y.I;});
	BIT bit;
	for(int i=1,j=0;i<=Q;i++){
		while(j<query[i].I){
			j++;
			for(pair<int,int> it:add_matrix[j])	bit.add(it.first,it.second);
		}
		query[i].Ans-=bit._ask(min(query[i].I+query[i].R,n));
	}
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>Tid>>T;
	while(T--){
		cin>>n>>Q>>(s+1);
		for(int i=1;i<=Q;i++)	cin>>query[i].I>>query[i].R,query[i].Ans=0,query[i].Id=i;
		for(int i=0;i<=n+1;i++)	pos_query[i].clear(),add_matrix[i].clear();
		solve1(),solve2();
		sort(query+1,query+Q+1,[&](const Query &x,const Query &y){return x.Id<y.Id;});
		for(int i=1;i<=Q;i++)	cout<<query[i].Ans<<'\n';
	}
	return 0;
}
```
