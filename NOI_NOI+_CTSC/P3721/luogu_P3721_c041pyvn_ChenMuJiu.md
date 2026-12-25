## 1. Solution

第一步离线所有操作，对所有关键值离散化，用关键值作为对应操作加入的点的编号。

我们不妨设 $rt$ 表示现在的根，$fa_x$ 表示 $x$ 的父亲，$ls_x,rs_x$ 分别表示 $x$ 的左右儿子。

通过手动模拟，我们可以得到一个结论，如果要将最小值旋转到根的位置，只需要进行几步操作：
$$
fa_{rs_x}\leftarrow fa_x\\
ls_{fa_x}\leftarrow rs_x\\
fa_x\leftarrow 0\\
rs_x\leftarrow rt\\
rt\leftarrow x
$$
同理，如果要将最大值旋转到根的位置，也只需要几步操作。
$$
fa_{ls_x}\leftarrow fa_x\\
rs_{fa_x}\leftarrow ls_x\\
fa_x\leftarrow 0\\
ls_x\leftarrow rt\\
rt\leftarrow x
$$
也就是说，除了 $x$ 的左右儿子和父亲，其余点之间的父子关系不会发生任何变化。这个结论证明不难，读者可尝试自证。

这个过程中的深度变化也是简单的，对于 $x$ 的子树整体 $-1$，然后全局 $+1$，最后将 $x$ 的深度置为 $1$ 即可。

对于最大值，$x$ 对应的子树是 $[fa_x+1,x-1]$ 中目前在树上的点，但是不用管，直接区间加即可，最小值对应的子树是 $[x+1,fa_x-1]$，同样直接处理即可。

现在我们来考虑插入操作，它一定会成为当前在树上的所有节点中，它的前驱的右儿子或者后继的左儿子，我们利用一个 set 维护当前所有点的编号，然后判断一下即可。

## 2. Code

```c++
/*by ChenMuJiu*/
/*略去缺省源与快读快写*/
int n;
#define pii pair<int,int>
int m,rt;
int tmp[N];
int fa[N],ch[N][2];
pii a[N];
set<int>st;
struct Binary_tree{
	int c[N];
	#define lowbit(x) (x&-x)
	void add(int x,int v){
		for(int i=x;i<=m;i+=lowbit(i))
			c[i]+=v;
	}
	void add(int l,int r,int v){
		if(l>r||v==0)return ;
		add(l,v),add(r+1,-v);
	}
	int query(int x){
		int res=0;
		for(int i=x;i;i-=lowbit(i))
			res+=c[i];
		return res;
	}
	void set(int x,int v){
		add(x,x,v-query(x));
	}
	#undef lowbit
}bit;
int cost;
void insert(int v){
	if(!rt){
		st.insert(v);
		rt=v;
		cost=1;
		bit.set(v,cost);
		return ;
	}
	auto it=st.insert(v).first;
	if(it==st.begin()){
		fa[v]=*next(it);
		ch[fa[v]][0]=v;	
	}else if(next(it)==st.end()){
		fa[v]=*prev(it);
		ch[fa[v]][1]=v;
	}else{
		if(ch[*next(it)][0]){
			fa[v]=*prev(it);
			ch[fa[v]][1]=v;	
		}else{
			fa[v]=*next(it);
			ch[fa[v]][0]=v;		
		}
	}
	cost=bit.query(fa[v])+1;
	bit.set(v,cost);
}
void ratote_mi(){
	int mi=*st.begin();
	cost=bit.query(mi);
	if(rt==mi)return ;
	int x=fa[mi],y=ch[mi][1];
	ch[x][0]=y;
	fa[y]=x;
	fa[mi]=0,ch[mi][1]=0;
	bit.add(mi+1,x-1,-1);
	
	ch[mi][1]=rt;
	fa[rt]=mi;
	bit.add(1,m,1);
	rt=mi;
	bit.set(mi,1);
}
void ratote_mx(){
	int mx=*st.rbegin();
	cost=bit.query(mx);
	if(rt==mx)return ;
	int x=fa[mx],y=ch[mx][0];
	ch[x][1]=y;
	fa[y]=x;
	fa[mx]=0,ch[mx][0]=0;
	bit.add(x+1,mx-1,-1);
	
	ch[mx][0]=rt;
	fa[rt]=mx;
	bit.add(1,m,1);
	rt=mx;
	bit.set(mx,1);
}
void delet_mi(){
	ratote_mi();
	st.erase(rt);
	rt=ch[rt][1];
	bit.add(1,m,-1);
}
void delet_mx(){
	ratote_mx();
	st.erase(rt);
	rt=ch[rt][0];
	bit.add(1,m,-1);
}
void solve(){
	for(int i=1;i<=n;i++){
		read(a[i].first);
		if(a[i].first==1){
			read(a[i].second);
			tmp[++m]=a[i].second;
		}
	}
	sort(tmp+1,tmp+m+1);
	m=unique(tmp+1,tmp+m+1)-tmp-1;
	for(int i=1;i<=n;i++)
		if(a[i].first==1)
			a[i].second=lower_bound(tmp+1,tmp+m+1,a[i].second)-tmp;
	for(int i=1;i<=n;i++){
		int opt=a[i].first;
		if(opt==1)
			insert(a[i].second);
		else if(opt==2)
			ratote_mi();
		else if(opt==3)
			ratote_mx();
		else if(opt==4)
			delet_mi();
		else delet_mx();
		write(cost),Nxt;
	}
}
#undef pii 
signed main(){
	read(n);
	solve();
}
```
