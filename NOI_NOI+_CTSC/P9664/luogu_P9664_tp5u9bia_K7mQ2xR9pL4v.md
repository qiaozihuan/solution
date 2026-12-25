考虑将每个字符串后面加一个特殊数字然后跑 SA。

我们对于后缀排序后，对于两个后缀的排名 $i,j\ (i<j)$，它们的最长公共前缀一定是 $\min_{k=i+1}^j h_k$。

于是，对于后缀 $i,j$ 所属的字符串 $in_i,in_j$，如果要连边的话，一定是存在代价为 $\min_{k=i+1}^j h_k$ 的一条边。

但是这样子边数是 $O(n^2)$ 的，不被接受。

考虑如何优化，我们发现选定左端点 $i$ 后的 $\min h_k$ 是单调不升的，于是套路地只计算排名在一起的两个后缀，不难发现当要连接 $i<j$ 时，一定可以找到一个 $i\leq k<j$ 并连接 $k,k+1$，可以上位替代这一过程。

复杂度是 $O(n \alpha(n))$ 的，注意控制常数。

```cpp
const int N = 4e6 + 19;
int sa[N], rnk[N], h[N], n, m, siz[N], cnt[N], tmp[N], a[N], in[N], L[N], R[N], p[N];
int s[N]; char t[N];
void get_sa() {
	for (int i=0;i<n;++i) sa[i]=i;
	sort(sa,sa+n,[&](int x,int y) { return s[x]<s[y]; } );
	for (int i=0;i<n;++i) if (i && s[sa[i]]==s[sa[i-1]]) rnk[sa[i]]=rnk[sa[i-1]];
	else rnk[sa[i]]=i;
	for (int w=1;w<n;w<<=1) {
		for (int i=0;i<w;++i) tmp[i]=i+n-w;
		for (int i=0,j=w;i<n;++i) if (sa[i]>=w) tmp[j++]=sa[i]-w;
		for (int i=0;i<n;++i) cnt[i]=0;
		for (int i=0;i<n;++i) cnt[rnk[i]]++;
		for (int i=1;i<n;++i) cnt[i]+=cnt[i-1];
		for (int i=n-1;~i;--i) sa[--cnt[rnk[tmp[i]]]]=tmp[i];
		bool ok=1;
		for (int i=0;i<n;++i) {
			if (i && rnk[sa[i]]==rnk[sa[i-1]] && (sa[i]+w<n?rnk[sa[i]+w]:-1) == (sa[i-1]+w<n?rnk[sa[i-1]+w]:-1)) {
				tmp[sa[i]]=tmp[sa[i-1]]; ok=0;
			} else tmp[sa[i]]=i;
		}
		for (int i=0;i<n;++i) rnk[i]=tmp[i];
		if (ok) break;
	}
	for (int i=0,k=0;i<n;++i) {
		if (!rnk[i]) continue;
		if (k) --k;
		while (s[sa[rnk[i]-1]+k]==s[i+k]) ++k;
		h[rnk[i]]=k;
	}
}
struct DSU {
	int f[N],siz[N];
	void init(int n) { for (int i=1;i<=n;++i) f[i]=i,siz[i]=1; }
	int find(int x) { return f[x]==x?x:f[x]=find(f[x]); }
	void merge(int x,int y) {
        x=find(x); y=find(y);
        if (siz[x]>siz[y]) swap(x,y);
        f[x]=y; siz[y]+=siz[x];
    }
} dsu;
struct Edge {
	int u, v, w;
} e[N];
signed main() {
	int q=read(),len=0;
	for (int i=1;i<=q;++i) {
		scanf("%s",t);
		for (int j=0;t[j];++j) {
			in[n]=i; s[n++]=t[j];
		}
		s[n++]=i+2e6;
	}
	long long ans=0;
	get_sa();
	for (int i=1;i<n;++i) {
		if (in[sa[i-1]]!=in[sa[i]] && in[sa[i-1]] && in[sa[i]]) {
			e[++len]={in[sa[i-1]],in[sa[i]],h[i]};
		}
	} dsu.init(N-1); int cnt=1;
	sort(e+1,e+1+len,[&](Edge a,Edge b) { return a.w>b.w; } );
	for (int i=1;i<=len;++i) {
		int fu=dsu.find(e[i].u),fv=dsu.find(e[i].v);
		if (fu==fv) continue;
		ans+=e[i].w; dsu.merge(fu,fv);
        if (++cnt==n) break;
	} write(ans);
	return 0;
}
```
