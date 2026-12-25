### [P5065 [Ynoi2014] 不归之人与望眼欲穿的人们](https://www.luogu.com.cn/problem/P5065)

模拟赛没做出来的一道分块好题。

首先有一个性质：**固定区间左端点后，不同的右端点最多有 $O(\log V)$ 个不同的或值**，其中 $V$ 是值域。

那么据此可以写出一个 $O(qn\log V)$ 的做法并得到 70pts。

我们现在要处理出一个数组 $b_i$ 表示区间长度小于等于 $i$ 时按位或的最大值是多少。这样查询时即可直接二分。

由于只有 $O(n\log V)$ 个不同的或值，所以考虑把区间的左端点往右移的过程中，维护出每个不同的或值及其位置。

可以用链表实现，当插入左端点 $l$ 时，将所有位置或上 $a_l$，将 $l$ 作为链表的头，然后对于相同的或值只保留最前面的一个。

每次修改都这样暴力重构。

考虑改进这个做法，瓶颈在于修改时所有位置都扫了一遍太浪费了。考虑分块，设块长为 $B$。

那么合法的区间分为在一个块中和跨越多个块的情况。

**在一个块中**

修改时用上面的做法暴力重构一个块，查询时枚举每个块接着做二分，复杂度 $O(q B\log V)$。

**跨越多个块**

还是运用上面的性质，一个块内的前缀或后缀只有 $O(\log V)$ 个不同的或值，那么总共有 $O(\frac nB\log V)$ 个不同的或值。考虑这样做：

记 $pos_i$ 为所在块的编号，$l_x,r_x$ 为块的左右端点。我们把一个区间 $[L,R]$ 拆成 $[L,l_{pos_R}-1][l_{pos_R},R]$ 分别贡献。

那么我们可以枚举块 $x$，用以 $l_x-1$ 结尾的后缀与 $l_x$ 开头的前缀合并在一起做贡献，由于前者与后者都有最多 $O(\log V)$ 个或值且都单调，所以可以双指针做。这一部分是 $O(q\frac n B\log V)$。

后者可以每次暴力重构时处理出一个 $pre_x$ 数组。

前者可以在从小往大枚举 $x$ 的过程中，用类似上面的方法来做，每次加入一个块时，加入其中 $O(\log V)$ 后缀，可以在重构时处理出一个 $suf_x$ 数组，然后将之前所有值或上这个块的或和，然后将重复元素删去，一样用链表维护。这一部分是 $O(q\frac n B \log V)$。

而处理 $pre_x,suf_x$ 都是 $O(qB\log V)$。

取 $B=O(\sqrt n)$ 时可以做到 $O(q\sqrt n\log V)$。

块长取 $280$ 时最慢的点可以跑到 [847ms](https://www.luogu.com.cn/record/202289845)。

代码：
```cpp
const int N=5e4+5,B=280;
int n,m,a[N];
int pos[N],L[N],R[N],bl;
int b[N/B+5][B+5],v[N],nxt[N];
int tpre[N/B+5],tsuf[N/B+5];
int sum[N/B+5];
pi pre[N/B+5][B+5],suf[N/B+5][B+5];
void make(int X) {
	fo(i,1,B) b[X][i]=0;
	sum[X]=0; nxt[R[X]]=0;
	fd(i,R[X],L[X]){
		sum[X]|=a[i];
		v[i]=a[i];
		if(i<R[X]) nxt[i]=i+1;
		int x=i;
		while(x) v[x]|=a[i],x=nxt[x];
		x=i;
		while(x) {
			while(nxt[x]&&v[x]==v[nxt[x]]) nxt[x]=nxt[nxt[x]];
			b[X][x-i+1]=max(b[X][x-i+1],v[x]);
			x=nxt[x];
		}
	}
	fo(i,1,B) b[X][i]=max(b[X][i-1],b[X][i]);
	tpre[X]=tsuf[X]=0;
	fo(i,L[X],R[X]) {
		int t=pre[X][tpre[X]].fi|a[i];
		if(t!=pre[X][tpre[X]].fi) pre[X][++tpre[X]]={t,i}; 
	}
	fd(i,R[X],L[X]) {
		int t=suf[X][tsuf[X]].fi|a[i];
		if(t!=suf[X][tsuf[X]].fi) suf[X][++tsuf[X]]={t,i};
	}
}
signed main(){
	read(n,m);
	fo(i,1,n) {
		read(a[i]);
	}
	for(int l=1,r;l<=n;l=r+1) {
		r=min(n,l+B-1);
		++bl;
		fo(i,l,r) pos[i]=bl;
		L[bl]=l,R[bl]=r;
		make(bl);
	}
	while(m--) {
		int opt; read(opt);
		if(opt==1) {
			int x,y;
			read(x,y);
			a[x]=y;
			make(pos[x]);
		}
		else {
			int K;
			read(K);
			int ans=1e9;
			fo(i,1,bl) {
				int l=1,r=B,res=1e9;
				while(l<=r) {
					int mid=(l+r)>>1;
					if(b[i][mid]>=K) res=mid,r=mid-1;
					else l=mid+1;
				}
				ans=min(ans,res);
			}
			int top=0;
			fu(i,1,bl) {
				int x=top;
				while(x) v[x]|=sum[i],x=nxt[x];
				fd(j,tsuf[i],1) {
					v[suf[i][j].se]=suf[i][j].fi;
					nxt[suf[i][j].se]=top;
					top=suf[i][j].se;
				}
				x=top;
				while(x) {
					while(v[nxt[x]]==v[x]) nxt[x]=nxt[nxt[x]];
					x=nxt[x];
				}
				x=top;
				fd(j,tpre[i+1],1) {
					while(x&&(v[x]|pre[i+1][j].fi)<K) x=nxt[x];
					if(!x) break;
					ans=min(ans,pre[i+1][j].se-x+1);
				}
			}
			if(ans==1e9) write("-1\n");
			else write(ans,'\n');
		}
	}
	return 0;
}
```
