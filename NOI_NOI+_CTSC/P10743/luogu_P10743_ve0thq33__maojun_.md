一个比较劣的做法。

---

一个显然的判定方法是把区间所有数排序，判断是否存在一个断点，使得前面的 OR 等于后面的 AND。

如果提出区间的 trie，暴力递归全树，记录前缀 OR 和后缀 AND，可以做到单次 $O(V)$。注意到前缀 OR 和后缀 AND 只有 $O(\log V)$ 种，在合法的时候往下递归，查询复杂度就是单次 $O(\log^2V)$。

但是需要用到子树 AND 和 OR，不可差分，要是可持久化 trie 的话可能需要 $\log^3$。考虑查询已经 $q\log^2V$ 了，修改可以乱来，只要信息是处理好的支持快速查询即可。

所以直接猫树分治，复杂度 $O(n\log n\log V+q\log^2V)$。

---

有一些判集合非空的细节，代码实现得比较抽象。

这份代码的复杂度可能需要这样证明：递归的时候始终会 $t\in[\operatorname{AND},\operatorname{OR}]$，如果 AND $\ne$ OR，由于段数不超过 $\log V$，这些递归不会超过 $\log^2V$，否则，只会单路递归，还是 $\log^2V$。

```cpp
const int N=1e5+5,K=29;
int n,q,a[N],ql[N],qr[N],qq[N],as[N];

const int S=N*(K+3);
int idx,rt[N],tr[S][2],Ad[S],Or[S],ct[S];
void ins(int&p,int d,int x){
	int q=++idx;tr[q][0]=tr[p][0];tr[q][1]=tr[p][1];
	Ad[q]=Ad[p]&x;Or[q]=Or[p]|x;ct[q]=ct[p]+1;p=q;
	if(!~d)return;ins(tr[p][x>>d&1],d-1,x);
}
bool qry(int p,int q,int d,int AD,int OR,int t,bool ox,bool oy){
	if((AD&OR)!=OR)return 0;
	if(!p&&!q)return ox&&oy&&OR==AD;
	if(!~d)return ct[p]+ct[q]>=2||(ox&&AD==t)||(oy&&OR==t);
	if(OR>>d&1)return qry(tr[p][1],tr[q][1],d-1,AD,OR|Or[tr[p][0]]|Or[tr[q][0]],t|1<<d,ox,oy||ct[p]||ct[q]);
	if(~AD>>d&1)return qry(tr[p][0],tr[q][0],d-1,AD&Ad[tr[p][1]]&Ad[tr[q][1]],OR,t,ox||ct[p]||ct[q],oy);
	return qry(tr[p][1],tr[q][1],d-1,AD,OR|Or[tr[p][0]]|Or[tr[q][0]],t|1<<d,ox,oy||ct[p]||ct[q])||
		qry(tr[p][0],tr[q][0],d-1,AD&Ad[tr[p][1]]&Ad[tr[q][1]],OR,t,ox||ct[p]||ct[q],oy);
}
void dvd(int l,int r,int L,int R){
	if(l==r||L>R)return;
	int md=l+r>>1;idx=0;
	for(int i=md;i>=l;i--)ins(rt[i]=i==md?0:rt[i+1],K,a[i]);
	for(int i=md+1;i<=r;i++)ins(rt[i]=i==md+1?0:rt[i-1],K,a[i]);
	int X=stable_partition(qq+L,qq+R+1,[&](int x){return ql[x]<=md&&md<qr[x];})-qq;
	for_each(qq+L,qq+X,[&](int x){as[x]=qry(rt[ql[x]],rt[qr[x]],K,Ad[0],Or[0],0,0,0);});
	int Y=stable_partition(qq+X,qq+R+1,[&](int x){return qr[x]<=md;})-qq;
	dvd(l,md,X,Y-1);dvd(md+1,r,Y,R);
}
int main(){
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++)scanf("%d",&a[i]);
	for(int i=1;i<=q;i++){scanf("%d%d",&ql[i],&qr[i]);qq[i]=i;}
	Ad[0]=-1;Or[0]=0;dvd(1,n,1,q);
	for(int i=1;i<=q;i++)puts(as[i]?"YES":"NO");
	return 0;
}
```
