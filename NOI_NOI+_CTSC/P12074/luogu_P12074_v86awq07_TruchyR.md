*报告，我看不出 $f_i$ 是凸的怎么办？*

*没事我们暴力一点也能草过去。*

注意，该题解非标算，复杂度是根号的。

由于没有用这个性质，$f_i$ 是凸的的证明请参照其他题解。


## 暴力

$n=1$ 时可以发现最终结果形如 $a_n-a_{n-1}+a_{n-2}-...$。

最后一个数一定是正的，所以考虑直接倒着做，这样就没后效性了。

翻转序列后，一次操作累加的是 $-a_i$ 还是 $a_i$ 其实只取决于选择的下标操作了奇数次还是偶数次。

由此可以设状态 $f_{i,j}$ 表示进行了前 $i$ 次操作，有 $j$ 个下标操作了偶数次结果的最大值。

初始 $f_{0,n}=0$，转移即 $f_{i,j+k}\leftarrow f_{i-1,j}-ka_i$，$k\in \{-1,1\}$。

复杂度 $O(nm)$，拼上子任务 $1$ 可以拿到可观的 $62$ 分。

## 优化

复杂度分析时默认 $n,m$ 同阶。

状态数已经达到 $O(nm)$ 以及这个转移似乎不好用线段树维护。

那我们直接对这个状态每 $B$ 行分块，直接从 $f_i$ 转移到 $f_{i+B}$。

对于 $1\leq j<B$ 和 $n-B<j\leq n$ 的部分，它们的转移是受边界限制的。对于这些 $O(B)$ 个下标直接暴力进行 $B$ 次转移就好了。

其他部分的转移没有限制，那么从 $j$ 转移到 $j-B+2k$ 的价值即从 $B$ 个数选 $k$ 个取反其余取正，和的最大值。这个直接初始全部取正，每次选最小的数取反即可。

这个就很容易看出来了，斜率不增，是凸的！你不用问我为什么现在看不出 $f_i$ 是凸的，我的理由是还有第一部分的转移。

那么从左往右扫转移到的 $j$，由凸可知如果有一对 $x<y$ 在 $j=z$ 时 $y$ 比 $x$ 更优，那么 $x$ 就永远不可能比 $y$ 更优。可以理解为 $x$ 被淘汰了。

于是扫的过程维护一个链表，按下标从小到大的顺序维护所有还没有被淘汰的位置。加入和淘汰下标的时候，可以二分出与这个下标相邻的两个下标 $x<y$ 中 $y$ 何时优于 $x$，然后在对应时间点删掉 $x$ 就好了。最后转移到 $j$ 的下标即为此时链表的头。

加入和删除的次数均不超过 $n$，转移的下标差不超过 $B$，所以这部分的复杂度是 $n\log B$，瓶颈在于二分。

把两个部分拼起来，总复杂度 $O(nB+\frac{n^2\log B}{B})$。

取 $B=\sqrt{n\log n}$，复杂度即为 $O(n\sqrt{n\log n})$。可以通过。

因为这题可能没想让这个复杂度过，所以需要一些精细实现。

::::info[完整代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define GP pair<int,int>
#define MP make_pair
using namespace std;
const int B=1000,MX=300005;int read();
int n,m,a[MX],b[MX],f[MX],g[MX],h[MX],res,hi;
int jl[MX],jr[MX];vector<int> v[MX];
priority_queue<int,vector<int>,greater<int> >q;
void update(int t){int o=(n^t)&1;
	for(int i=o;i<=n;i+=2) g[i]=-1e18;
	for(int i=o^1;i<=n;i+=2){
		if(i>0) g[i-1]=max(g[i-1],f[i]+a[t]);
		if(i<n) g[i+1]=max(g[i+1],f[i]-a[t]);
		f[i]=-1e18;
	}for(int i=o;i<=n;i+=2) f[i]=g[i];
}
int get(int i,int l){return g[l]+h[i-l];}
void solve(int i,int l,int r){
	if(l>n || r>n) return;
	int L=1,R=min(B,(n-i+2)>>1);
	if(get(i,r)>=get(i,l)) L=R=0;
	while(L<R){int mid=(L+R)>>1;
		if(h[i+mid*2-r]+g[r]>=h[i+mid*2-l]+g[l]) R=mid; else L=mid+1;}
	R*=2;if(i+R<=n) v[i+R].emplace_back(l);
}
signed main(){
	int T=read();while(T--){
		n=read();m=read();
		for(int i=m;i>=1;i--) a[i]=read();
		for(int i=0;i<n;i++) f[i]=-1e18; f[n]=0;
		if(n*m<=MX*B){
			for(int t=1;t<=m;t++){update(t);}
		}else{
			int Flg=1;
			for(int i=1;i<=m;i++) if(a[i]!=a[1]) Flg=0;
			if(Flg){
				int w=0;
				if(m<=n) w=m;
				else if((m^n)&1) w=n-1;
				else w=n;
				printf("%lld\n",a[1]*w);
				continue;
			}
			for(int L=1,R=B;L<=m;L+=B,R+=B){
				if(R>m){
					for(int i=L;i<=m;i++) update(i);
				}else{
					while(q.size()){q.pop();}int tot=0;
					for(int i=L;i<=R;i++){q.push(a[i]);tot+=a[i];}
					for(int i=0;i<=n+1;i++) g[i]=h[i]=-1e18;
					h[0]=tot;hi=-B;
					for(int i=-B+2;i<=B;i+=2){
						tot-=q.top()*2;q.pop();
						h[i+B]=tot;
					}
					for(int i=B;i<=n-B;i++){
						g[i+hi]=f[i];f[i]=-1e18;}
					for(int t=L;t<=R;t++){
						int nt=t-L+1,o=(n^t)&1,oo=t&1;
						int al=min(n,B+nt),ar=max(0ll,n-B-nt);
						for(int i=o;i<=al;i+=2) b[i]=-1e18;
						for(int i=n-oo;i>=ar;i-=2) b[i]=-1e18;
						for(int i=o^1;i<=al;i+=2) {
							if(i>0) b[i-1]=max(b[i-1],f[i]+a[t]);
							if(i<n) b[i+1]=max(b[i+1],f[i]-a[t]);
							f[i]=-1e18;
						}
						for(int i=n-(oo^1);i>=ar;i-=2) {
							if(i>0) b[i-1]=max(b[i-1],f[i]+a[t]);
							if(i<n) b[i+1]=max(b[i+1],f[i]-a[t]);
							f[i]=-1e18;
						}
						for(int i=o;i<=al;i+=2) f[i]=b[i];
						for(int i=n-oo;i>=ar;i-=2) f[i]=b[i];
					}
					jl[n+1]=jr[n+1]=n+1;
					for(int i=n&1;i<=n;i+=2){
						if(g[i]>-1e17){
							jr[i]=n+1,jl[i]=jl[n+1];
							jl[n+1]=i,jr[jl[i]]=i;
							solve(i,jl[i],i);
						}
						while(v[i].size()){
							int ps=v[i][v[i].size()-1];
							v[i].pop_back();if(!jl[ps]) continue;
							jr[jl[ps]]=jr[ps],jl[jr[ps]]=jl[ps];
							solve(i,jl[ps],jr[ps]);jl[ps]=0;
						}f[i]=max(f[i],get(i,jr[n+1]));
					}
				}
				for(int i=0;i<=n;i++) if((n^min(R,m)^i)&1) f[i]=-1e18;
			}
		}
		res=-1e18;
		for(int i=0;i<=n;i++) res=max(res,f[i]);
		printf("%lld\n",res);
	} 
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```
::::
