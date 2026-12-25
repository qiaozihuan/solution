这个真的是紫题吗，就这个代码难度而言，too hard fo me...

注意到区间排序和 ODT 一样拥有优良的性质，我们可以维护一些极长的排序区间，用动态开点线段树维护其中的具体数值。那么每次我们只需要线段树分裂然后合并合并就行了。

时间复杂度：$\mathcal O(n\log n)$。大常，好在不卡常。

```cpp
const int MAXN=1e6+5;
int n,m,p,q,a[MAXN];bool vis[MAXN];
struct SegmentTree{
int son[MAXN*32][2],siz[MAXN*32],cnt[MAXN*32],did[MAXN*32],dtop,tot;
inline int newnode(){
	const int x=(dtop?did[dtop--]:++tot);
	return x;
}
inline void del(const int &x){
	did[++dtop]=x;
	son[x][0]=son[x][1]=siz[x]=cnt[x]=0;
	return;
}
inline void pushup(const int &id){
	siz[id]=siz[son[id][0]]+siz[son[id][1]];
	cnt[id]=cnt[son[id][0]]+cnt[son[id][1]];
}
inline int upd(const int x,const int l=1,const int r=n){
	const int id=newnode();
	if(l==r){
		siz[id]=1;cnt[id]=(!vis[x]);vis[x]=true;
		return id;
	}
	const int mid=l+r>>1;
	if(x<=mid) son[id][0]=upd(x,l,mid);
	else son[id][1]=upd(x,mid+1,r);
	pushup(id);
	return id;
}
inline int query(const int id,int sz,const int o,
	const int l=1,const int r=n){
	if(l==r) return cnt[id];
	int mid=l+r>>1;
	if(sz<siz[son[id][o]]){
		if(o==0) return query(son[id][o],sz,o,l,mid);
		else return query(son[id][o],sz,o,mid+1,r);
	}else{
		int ans=cnt[son[id][o]];
		sz-=siz[son[id][o]];
		if(sz){
			if(o==0) return ans+query(son[id][!o],sz,o,mid+1,r);
			else return ans+query(son[id][!o],sz,o,l,mid);
		}else return ans;
	}
}
inline void split(int &p,int &q,int sz,const int o,
	const int l=1,const int r=n){
	if(!p) return;
	if(sz==0) return;
	if(sz==siz[p]) return swap(p,q),void();
	if(!q) q=newnode();
	if(l==r){
		siz[q]=siz[p]-sz;siz[p]=sz;cnt[q]=0;
		return;
	}
	const int mid=l+r>>1;
	if(sz<siz[son[p][o]]){
		swap(son[q][!o],son[p][!o]);
		if(o==0) split(son[p][o],son[q][o],sz,o,l,mid);
		else split(son[p][o],son[q][o],sz,o,mid+1,r);
	}else{
		sz-=siz[son[p][o]];
		if(sz){
			if(o==0) split(son[p][!o],son[q][!o],sz,o,mid+1,r);
			else split(son[p][!o],son[q][!o],sz,o,l,mid);
		}else{
			swap(son[p][!o],son[q][!o]);
		}
	}
	pushup(p);pushup(q);
	if(siz[p]==0) del(p);
	if(siz[q]==0) del(q);
}
inline int merge(const int &p,const int &q,const int l=1,const int r=n){
	if(!p||!q) return p|q;
	siz[p]+=siz[q];cnt[p]+=cnt[q];
	const int mid=l+r>>1;
	son[p][0]=merge(son[p][0],son[q][0],l,mid);
	son[p][1]=merge(son[p][1],son[q][1],mid+1,r);
	del(q);
	return p;
}
}T;
struct BIT{
int a[MAXN];
inline void add(int x,int r){
	while(x<=n)a[x]+=r,x+=(x&-x);
}
inline int ask(int x){
	int r=0;while(x)r+=a[x],x-=(x&-x);return r;
}
}B;
struct seg{mutable int l,r,o,rt;};// o=0:升序，o=1 降序
inline bool operator <(const seg x,const seg y){return x.l<y.l;}
set<seg> se;
inline It split(const int &x){
	if(x==0) exit(0);
	if(x>n) return se.end();
	It it=--se.upper_bound((seg){x,0,0,0});
	if(x==it->l) return it;
	B.add(it->r,-T.cnt[it->rt]);
	q=0;
	T.split(it->rt,q,x-it->l,it->o);
	B.add(it->r,T.cnt[q]);
	B.add(x-1,T.cnt[it->rt]);
	se.insert((seg){x,it->r,it->o,q});
	it->r=x-1;
	return ++it;
}
inline void split(const int &l,const int &r,const int &o){
	It le=split(l),ri=split(r+1);
	register int rt=0;
	for(It it=le;it!=ri;it++){
		B.add(it->r,-T.cnt[it->rt]);
		rt=T.merge(rt,it->rt);
	}
	se.erase(le,ri);
	B.add(r,T.cnt[rt]);
	se.insert((seg){l,r,o,rt});
}
inline int query(const int &x){
	int ans=B.ask(x);
	It it=--se.upper_bound((seg){x,0,0,0});
	if(x==it->r) return ans;
	return ans+T.query(it->rt,x-it->l+1,it->o);
}
bool Med;
int main(){
	ios::sync_with_stdio(false);
	// freopen("Otomachi_Una.in","r",stdin);
	// freopen("Otomachi_Una.out","w",stdout);
	cerr<<"Memory: "<<(&Mbe-&Med)*1.0/1024/1024<<'\n';
	n=read(),m=read();
	int lans=0;
	for(register int i=1;i<=n;i++){
		a[i]=read();
		if(!vis[a[i]]) B.add(i,1);
		se.insert((seg){i,i,0,T.upd(a[i])});
	}
	for(register int i=1;i<=m;i++){
		register int l=read()^lans,r=read()^lans,x=read()^lans;
		if(l<=r) split(l,r,0);
		else split(r,l,1);
		write(lans=query(x));
	}
	cerr<<"Running time: "<<1.*clock()/CLOCKS_PER_SEC<<'\n';
	return 0;
}
```
