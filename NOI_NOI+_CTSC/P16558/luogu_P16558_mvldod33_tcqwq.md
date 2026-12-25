**Upd：补充了实现方式以及代码**。

细节比较少的一个做法。

先考虑一个 $O(n^3 \log n+q)$ 的暴力。对于两个人 $i,j$，他们的左右位置关系只会变化最多一次。那么可以预处理 $O(n^2)$ 个三元组 $(t,i,j)$，表示 $t$ 时刻 $i,j$ 这两个人的左右位置关系变化了。左右端点 $0,L$ 也可以看做两个不动的人去处理。

上面的 $t$ 可以分割出若干个时间段，每个时间段内人的相对顺序不变。我们对每个时间段做如下处理：

> 枚举每一个间隙，记这两个人编号是 $a,b$，如果这个间隙放的下，则要求 $(v_b-v_a)t \ge C+x_a-x_b$，解不等式可以得到合法的 $t$ 的范围。具体一点：
> 
> - 对于 $v_a=v_b$，记录 $x_b-x_a$ 的最大值 $D$，如果 $D \ge C$ 则这个时间段内的任意 $t$ 都合法。
> - 对于 $v_a<v_b$，记录 $\frac{C+x_a-x_b}{v_b-v_a}$ 的最小值 $R$，如果 $t \ge R$ 则合法。
> - 对于 $v_a>v_b$，记录 $\frac{C+x_a-x_b}{v_b-v_a}$ 的最大值 $L$，如果 $t \le L$ 则合法。

回答问询，只需要双指针定位到对应的时间段，再看 $t$ 是否满足上面三条限制的任意一条即可。

---

考虑优化。我们从小到大对 $t$ 扫描线，维护人的相对顺序，同时维护每个人的位置。

每一个三元组 $(t,i,j)$ 本质可以看作交换两个人的位置。更新只用考虑 $i,j$ 附近 $O(1)$ 个间隙的贡献，可以对 $L,R,D$ 分别开一个 `set` 维护。

做完了…吗？

会发现一个重大问题：某个时刻 $t$ 有至少三个人坐标重合了，因为交换的顺序问题会出现错误。

考虑一个事实。他们在 $t$ 时刻一定是连续排列的，并且在 $t$ 时刻之前，顺序是速度小的在右边，在 $t$ 时刻之后，又变成速度大的在右边。

那我们干脆一点，直接把这些人**按照速度重新排序**即可，并调整 `set` 中的贡献。就真的做完了。

这里我的实现是，将 $t$ 相同的三元组 $(t,i,j)$ 拎出来，**只去观察 $t$ 时刻前 $i,j$ 两人相邻的三元组**即可找到需要重新排序的每个连续段。

时间复杂度 $O(n^2 \log n + q)$。常数比想象中的小很多。

::::info[Code]
代码里的 `frac` 是分数结构体，重载运算符的部分我没有放进来。
```cpp
#define N 1111
#define M 555555
#define ll long long
#define inf ((ll)2e9)
int n,m,L,q,top,x[N],v[N],pos[N],idx[N],stk[N];
bool ok[N],vis[N];
ll C;
struct frac{ ll p,q; } l[M],r[M],d[M];
struct tup{ int x,y; frac t; } qwq[M];
multiset<frac> lf,rt,dis;
inline frac mk(ll x,ll y){
	if(y < 0) return (frac){-x,-y};
	return (frac){x,y};
}
inline frac mk(ll x){
	return (frac){x,1};
}
inline bool in(int x){
	return pos[n - 1] <= pos[x] && pos[x] <= pos[n]; 
}
inline void ins(int a,int b){
	if(!in(a) || !in(b)) return;
	if(v[a] == v[b]){ dis.insert(mk(x[b] - x[a])); return; }
	frac tmp = mk(C + x[a] - x[b],v[b] - v[a]);
	if(v[b] > v[a]) rt.insert(tmp);
	else lf.insert(tmp);
}
inline void del(int a,int b){
	if(!in(a) || !in(b)) return;
	if(v[a] == v[b]){ dis.erase(dis.find(mk(x[b] - x[a]))); return; }
	frac tmp = mk(C + x[a] - x[b],v[b] - v[a]);
	if(v[b] > v[a]) rt.erase(rt.find(tmp));
	else lf.erase(lf.find(tmp));
}
inline bool cmpx(int a,int b){
	return x[a] != x[b] ? x[a] < x[b] : v[a] < v[b];
}
inline bool cmpv(int a,int b){
	return v[a] != v[b] ? v[a] < v[b] : x[a] < x[b];
}
signed main(){
	cin.tie(0); cout.tie(0);
	ios::sync_with_stdio(0);
	cin>>n>>C>>L;
	for(int i = 1;i <= n;i++) cin>>x[i]>>v[i];
	x[++n] = 0; x[++n] = L;
	for(int i = 1;i <= n;i++)
		for(int j = i + 1;j <= n;j++){
			if(v[i] == v[j]) continue;
			frac t = mk(x[j] - x[i],v[i] - v[j]);
			if(mk(0) < t) qwq[++m] = (tup){i,j,t};
		}
	sort(qwq + 1,qwq + m + 1);
	for(int i = 1;i <= n;i++) idx[i] = i;
	sort(idx + 1,idx + n + 1,cmpx);
	for(int i = 1;i <= n;i++) pos[idx[i]] = i;
	for(int i = 2;i <= n;i++) ins(idx[i - 1],idx[i]);
	l[0] = !lf.empty() ? *lf.rbegin() : mk(-inf);
	r[0] = !rt.empty() ? *rt.begin() : mk(inf);
	d[0] = !dis.empty() ? *dis.rbegin() : mk(-inf);
	qwq[0].t = mk(0);
	for(int i = 1;i <= m;i++){
		int j = i; top = 0;
		while(j <= m && qwq[j].t == qwq[i].t){
			int a = pos[qwq[j].x],b = pos[qwq[j].y];
			if(a > b) swap(a,b);
			if(b == a + 1){
				ok[a] = 1;
				if(!vis[a]) vis[a] = 1,stk[++top] = a;
				if(!vis[b]) vis[b] = 1,stk[++top] = b;
			}
			j++;
		}
		j--;
		sort(stk + 1,stk + top + 1);
		for(int l = 1;l <= top;l++){
			int r = l;
			while(r <= top && ok[stk[r]]) r++;
			int c = stk[l],d = stk[r];
			if(c > 1) del(idx[c - 1],idx[c]);
			if(d < n) del(idx[d],idx[d + 1]);
			for(int k = c;k < d;k++) del(idx[k],idx[k + 1]);
			sort(idx + c,idx + d + 1,cmpv);
			for(int k = c;k <= d;k++) pos[idx[k]] = k;
			if(c > 1) ins(idx[c - 1],idx[c]);
			if(d < n) ins(idx[d],idx[d + 1]);
			for(int k = c;k < d;k++) ins(idx[k],idx[k + 1]);
			l = r;
		}
		for(int l = 1;l <= top;l++) vis[stk[l]] = ok[stk[l]] = 0;
		i = j;
		l[i] = !lf.empty() ? *lf.rbegin() : mk(-inf);
		r[i] = !rt.empty() ? *rt.begin() : mk(inf);
		d[i] = !dis.empty() ? *dis.rbegin() : mk(-inf);
	}
	cin>>q;
	int p = 1;
	while(q--){
		int z;
		cin>>z;
		frac t = mk(z);
		while(p <= m && qwq[p].t <= t) p++;
		bool flg = mk(C) <= d[p - 1] || t <= l[p - 1] || r[p - 1] <= t;
		cout<<(flg ? 'Y' : 'N')<<'\n';
	}
}
```
::::
