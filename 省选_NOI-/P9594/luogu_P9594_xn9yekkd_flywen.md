~~建议降蓝~~。

这是一道多么优秀的线段树优化动态规划题啊！

观察合法条件：要么颜色相同，要么不交。非常好的性质，因为如果令线段按照左端点 $l_i$ 从小到大排序，添加线段就只需要要求最后颜色与 $c_i$ 相同（因为不可能只覆盖 $[l_i,r_i]$ 的一部分）或者就完全不交。

考虑设计动态规划状态，定义 $f_{i,c}$ 为颜色为 $c$ 的线段覆盖到位置 $i$ 的最大权值。

最后颜色与 $c_i$ 相同时，上一次覆盖到任何位置都合法：

$$f_{r_i,c_i}\leftarrow\max_{j\leq r_i}f_{j,c_i}+w_i$$

与 $[l_i,r_i]$ 完全不交时，任意颜色都合法：

$$f_{r_i,c_i}\leftarrow\max_{j<l_i}\max_cf_{j,c}+w_i$$

注意到转移顺序 $r_i$ 并非从左到右，因为区间可能存在包含关系。我们会先处理大区间，再处理小区间。所以我们还需要处理小区间对后面的贡献。具体地，对于 $j>r_i$，$f_{j,c_i}$ 加上 $w_i$。

考虑用线段树进行优化。每个颜色开一个线段树，动态开点。操作有区间最大值、单点更新和区间加。

$\max\limits_{j<l_i}\max\limits_cf_{j,c}$ 可以每次往 $r_i$ 位置打一个 $c_i$ 标记，处理到 $l_{i'}=r_i$ 时查询 $[1,l_{i'}-1]$ 并更新即可。

时间复杂度 $O(n\log n)$。

核心代码如下：
```cpp line-numbers
void modify(int &x,int l,int r,int ql,int qr,int v); //区间加
void Modify(int &x,int l,int r,int q,int v); //单点更新
int qry(int x,int l,int r,int ql,int qr); //区间最大值

for(int i=1,j=1;i<=n;++i){
	while(j<ln[i].l){
		for(auto x:undo[j])mx=max(mx,qry(rt[x],1,unq,1,ln[i].l-1));
		++j;
	}
	undo[ln[i].r].push_back(ln[i].c); //加标记
	int q=max(mx,qry(rt[ln[i].c],1,unq,1,ln[i].r))+ln[i].w;
	Modify(rt[ln[i].c],1,unq,ln[i].r,q);
	if(ln[i].r<unq)modify(rt[ln[i].c],1,unq,ln[i].r+1,unq,ln[i].w);
	ans=max(ans,seg[rt[ln[i].c]].mx);
}
```
