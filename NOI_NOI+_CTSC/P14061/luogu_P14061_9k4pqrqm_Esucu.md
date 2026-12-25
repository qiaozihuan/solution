前言：感谢 @Rainbow_qwq @StarSilk @_Acheron_ 对算法的改进和补充，感谢 @Esucu 天天颓废对作者提供的精神滋养。

笑话：本来想叫 I hate log 的，被 @Esucu 驳回了。

### Subtask 1

爆搜或者其他暴力或乱搞做法。

### Subtask 2

暴力 dp。先用区间 dp 或者哈希等算法处理一下回文串的信息，对每个询问的 $l,k$ 分别处理。对于一个固定的 $l,k$，记 $f_i$ 表示区间 $[l,i]$ 的答案，暴力转移即可做到 $O(qn^2)$。

### Subtask 3

注意到一个重要性质：只会选 $k$ 串或 $k+1$ 串。正确性就考虑如果你选了更长的回文串，那把他两边同时往中间缩，直至长度为 $k$ 或 $k+1$ ，这样还能空出更多空间，以选取其他回文串。

可以把 dp 的转移优化到 $O(1)$。

时间复杂度 $O(qn)$。
### Subtask 4

dp 似乎无法优化了。发现很能贪心的样子，于是考虑贪心。

正确的贪心策略：

1.若当前位置是一个 $k$ 串的起始，则选取这个串。

2.否则若当前位置是一个 $k+1$ 串的起始，则选取这个串。

3.否则跳到下一个位置。

证明考虑因为每个回文串贡献都是 $1$，选后面的不如选尽量前面的，所以前面能选就选。

用这个策略贪心直接跳可以过 Subtask 3。

跳的过程是类似的，所以可以用倍增优化。预处理出每个位置往后选取一个串后的位置（就是这个串的末尾 $+1$），然后询问时倍增一下，跳出 $r$ 了就结束。

判断一个位置是否是 $k$ 或 $k+1$ 串的起始，二分哈希就行。

时间复杂度 $O((n+q)\log n)$。

### 正解

现在 $k$ 不同了。为了不受 $k$ 的限制继续维护回文串的信息，我们使用 manacher 算法。维护信息和跳的时候都在回文中心上考虑，相应地，我们设 $nxt$ 为当前下一个可以选取的回文串的中心，每次还是跳 $nxt$ 即可。

这样还有个好处就是我们不用再去考虑长度为 $k$ 还是 $k+1$ 的问题了，因为以一个位置为回文中心的所有回文串长度都是奇数或都是偶数，不可能既存在 $k$ 又存在 $k+1$。

结合 Subtask 4 的倍增做法和暴力跳做法，容易想到**根号分治**。

- 对于 $k$ 小于阈值 $B$ 的询问：

沿用该倍增做法，预处理 $O(nB\log n)$，查询 $O(q\log n)$。发现复杂度不平衡，想到 $O(\log n) - O(\log n)$ 是可以平衡成 $O(1) -  O(\sqrt n)$ 的，即把 $O(n\log n)$ 预处理，$O(\log n)$ 查询的倍增改成 $O(n)$ 预处理，$O(\sqrt n)$ 查询的分块，类似经典题[弹飞绵羊](https://www.luogu.com.cn/problem/P3203)的处理方式。

具体地，先分块，记 $jmp_i$ 表示从 $i$ 这个位置开始跳 $nxt$，跳出该块时的位置，同时记 $f_i$ 表示跳的次数，可以 $O(n)$ 把它预处理出来。查询时若当前所在的位置 $i$ 和询问区间的右端点 $r$ 不在同一块中，则令 $ans_i\leftarrow ans_i+f_i$，$i\leftarrow jmp_i$，然后继续这样跳。否则暴力跳 $nxt$。记块长为 $S$，查询复杂度为 $O(\frac{n}{S}+S)$，取 $S=\sqrt n$，时间复杂度为 $O(nB)$ 预处理，$O(q\sqrt n)$ 查询。

但是空间复杂度是 $O(nB)$ 的很不牛，原因是对于每个小于 $B$ 的 $k$ 我们都存了其每个位置的 $nxt$。如果只有一种 $k$，那就不用乘 $B$ 了。所以想到把询问离线，按 $k$ 排序，每次遇到新的 $k$ 才把他每个位置的 $nxt$ 处理出来覆盖掉原有的，于是空间复杂度 $O(n)$。

- 对于 $k$ 大于等于阈值 $B$ 的询问：

发现答案不大，可以暴力跳 $nxt$。但是无法预处理出 $nxt$。考虑跳 $nxt$ 的过程是什么，令以位置 $i$ 为中心的最长回文半径为 $p_i$，那跳 $nxt$ 就是跳到某个位置之后第一个 $p$ 值大于等于 $k$ 的位置。最直接的方法是 st 表预处理，查询时二分（也可以说是倍增），但这样是带 $\log$ 的。

#### Solution 1

考虑优化找 $nxt$ 的过程。

考虑在 $p$ 数组的值域上从小到大扫描线，相当于每次 ban 一个位置，查询一个位置的后继，可以用序列并查集处理。具体地，ban 位置 $i$ 时将 $i$ 与 $i+1$ 合并，查询时查 $i$ 所在区间的右端点。这样就在均摊 $O(1)$ 的复杂度内找到 $nxt$，因为每个询问最多跳 $\dfrac{n}{B}$ 次就跳完了，所以时间复杂度 $O((n+q)\dfrac{n}{B})$。注意因为只有 $O(n)$ 次合并，所以复杂度是不带 $\alpha(n)$ 的。

#### Solution 2

考虑继续发扬平衡复杂度智慧。

省流：还是弹飞绵羊。

注意到，只有 $n$ 个位置，但是有 $\frac{n^2}{B}$ 次查询，可以考虑一种 $O(\sqrt n)$ 插入回文中心，$O(1)$ 查询 $nxt$ 的方法。具体地，先类似 $k$ 较小时的做法，对序列分块。把回文中心按回文半径，询问按 $k$ 值从大到小排序。按 $k$ 从大到小扫描线，每次加入一个回文中心，并维护两个信息：

1.其块内每个位置，在该块内往右的最近的满足长度限制的回文中心。

2.对每个块维护其第一个位置往右最近的满足长度限制的回文中心（不一定要在这个块内）。

取块长为 $\sqrt n$，这样维护是 $O(\sqrt n)$ 的。

查询时，先看块内能不能跳，能就跳，不能就跳到块外，这样跳一次是 $O(1)$ 的。

总体时间复杂度 $O(n\sqrt n+\frac{nq}{B})$。

因为~~懒~~这种做法类似 $$k$$ 较小时的做法，为了给读者带来更多样化的体验，所以我没写这种做法。

取 $B=\sqrt n$，时间 $O((n+q)\sqrt n)$，空间 $O(n)$。

以上两个去掉 $\log$ 的优化，写 $0$ 个可以通过 Subtask 5，写 $1$ 个可以通过 Subtask 6，写 $2$ 个可以通过 Subtask 7。

空间带根号的话可以时间换空间，视常数可以通过 Subtask 5 or 6。

### Code
```cpp
#include<bits/stdc++.h>
#define pb push_back
#define R(pos,k) (pos+k+((pos&1)^(k&1)))
//表示回文中心为 pos，查询的回文串长度限制为 k 时，第一个可以被下一个回文串覆盖的位置。
//+((pos&1)^(k&1))是为了让它处在 manacher 的分隔符上，方便后续处理 
using namespace std;
const int N=4e5+10,B=700,S=1200; 
int n,m,d[N],l,r,k,ans[N];
char s[N];
inline int read(){
	int s=0; char c=getchar();
	while(!isdigit(c)) c=getchar();
	while(isdigit(c)) s=(s<<3)+(s<<1)+(c^48),c=getchar();
	return s;
}
void write(int x){
	if(x>9) write(x/10);
	putchar(x%10^48);
}
void manacher(){
	s[++n]='#'; 
	char c=getchar();
	while(c<'a'||c>'z') c=getchar();
	while(c>='a'&&c<='z') s[++n]='.',s[++n]=c,c=getchar();
	s[++n]='.';
	for(int i=1,mid=0,r=0;i<=n;i++){
		if(i<=r) d[i]=min(d[mid*2-i],r-i+1);
		while(s[i-d[i]]==s[i+d[i]]) ++d[i];
		if(d[i]+i-1>r) r=d[i]+i-1,mid=i;
	}
	for(int i=1;i<=n;i++) --d[i];//使添加分隔符后的回文半径恰为原回文串的长度 
}
struct sub1{
	int m,pos[N],ks,ed[N],nxtm[N],nxt[N],jmp[N],f[N];
	//nxtm[i] 为 [i,n] 中第一个回文串大于等于 k 的位置，与 nxt 的区别是 nxt 还要考虑当前回文串向右占据的那些位置，这些位置不能被下一个回文串再次覆盖。 
	struct vv{
		int l,r,k,id;
	}q[N];
	void ins(int l,int r,int k,int id){
		q[++m]={l,r,k,id};
	}
	void init(){
		for(int i=1;i<=n;i++) pos[i]=(i+S-1)/S;
		ks=pos[n];
		for(int i=1;i<=ks;i++) ed[i]=min(i*S,n);
	}
	void rebuild(int k){
		nxt[n+1]=jmp[n+1]=n+1; 
		for(int i=n,mid=n+1;i;i--){
			if(d[i]>=k) mid=i;
			nxtm[i]=mid;
			if(d[i]>=k){
				f[i]=1;
				if(R(i,k)+k<=n) jmp[i]=nxt[i]=nxtm[R(i,k)+k];
				//R(i,k)+k 表示查询的为 k，当前站在 i 这个回文中心时，下一个回文中心第一个可选取的位置，下文同理
				//即下一个回文中心要在 [R(i,k)+k,n] 中选取。
				//建议读者自己对奇偶分讨一下以理解 
				else jmp[i]=nxt[i]=n+1;
				if(jmp[i]<=ed[pos[i]]) f[i]+=f[jmp[i]],jmp[i]=jmp[jmp[i]];	
			}
		}
	}
	void solve(){
		init();
		sort(q+1,q+m+1,[](vv x,vv y){return x.k<y.k;});
		for(int i=1;i<=m;i++){
			int k=q[i].k,r=q[i].r;
			if(k!=q[i-1].k) rebuild(k);
			if(q[i].l+k>r) continue;
			int now=nxtm[q[i].l+k],cnt=0;//先让 now 跳到第一个回文中心上方便后续处理，sub2 中的同理。 
			while(R(jmp[now],k)<=r)
				cnt+=f[now],now=jmp[now];
			while(R(nxt[now],k)<=r)
				cnt++,now=nxt[now];
			if(R(now,k)<=r) cnt++;//最后这个之前没算，记得算上
			ans[q[i].id]=cnt;
		}
	}
}s1;
struct sub2{
	int m,p[N];
	struct vv{
		int l,r,k,id;
	}q[N];
	void ins(int l,int r,int k,int id){
		q[++m]={l,r,k,id};
	}
	struct DSU{
		int f[N];
		void init(){
			for(int i=0;i<=n+1;i++) f[i]=i;
		}
		int find(int x){
			return x==f[x]?x:f[x]=find(f[x]);
		}
		void unio(int x){//x 向 x+1 合并 
			f[x]=find(x+1);
		}
	}dsu;
	void solve(){
		sort(q+1,q+m+1,[](vv x,vv y){return x.k<y.k;});
		for(int i=1;i<=n;i++) p[i]=i;
		sort(p+1,p+n+1,[](int x,int y){return d[x]<d[y];});
		dsu.init();
		for(int i=1,j=1;i<=m;i++){
			int l=q[i].l,r=q[i].r,k=q[i].k,now;
			while(j<=n&&k>d[p[j]]) dsu.unio(p[j]),++j;
			if(l+k<=n) now=dsu.find(l+k);
			else now=n+1;
			while(R(now,k)<=r){
				++ans[q[i].id];
				if(R(now,k)+k<=n) now=dsu.find(R(now,k)+k);
				else now=n+1;
			}
		}
	}
}s2;
signed main(){
	read(); m=read();
	manacher(); 
	for(int i=1;i<=m;i++){
		l=read(); r=read(); k=read();
		if(k<=B) s1.ins(l*2,r*2+2,k,i);
		else s2.ins(l*2,r*2+2,k,i);
	}
	s1.solve();
	s2.solve();
	for(int i=1;i<=m;i++) write(ans[i]),putchar('\n');
	return 0;
}
```
