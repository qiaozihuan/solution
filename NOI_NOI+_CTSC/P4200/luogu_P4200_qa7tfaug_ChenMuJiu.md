## Description

现在有 $n$ 只鸟，每一只鸟有一个威武值 $w_i$，并且初始位置为 $(x_i,y_i)$，定义一只鸟的在一个时刻的团结值为这个时刻和它处于同一个位置的鸟的数量，在一个时刻的士气值为这个时刻和它处于同一个位置的鸟的最大威武值，注意：无论是团结值还是士气值都**不计算**这只鸟本身。

同时还有 $t$ 个时刻，发出一个形如 $(v,x,y)$ 的指令，表示将标号为 $v$ 的鸟移动到 $(x,y)$ 这个位置。

现在询问**包括初始时刻在内**的所有时刻中，每一只鸟**士气值的最大值**和**团结值的最大值**的乘积。

## Solution

我们首先把操作离线，将所有涉及到的坐标离散化，方便我们接下来的操作，当然，由于这里不强制要求大小关系在离散化后依然相同，所以使用一个 map 去记录也是可以的。

然后我们考虑一次操作对于每一只鸟的影响，对于移动到 $(x,y)$ 的这只鸟 $v$，如果 $(x,y)$ 这个位置上本来就有 $m$ 只鸟，他们的威武值的最大值为 $mx$，那么我们就使用 $m$ 更新 $v$ 的团结值，使用 $mx$ 更新 $v$ 的士气值，反之，同样使用 $m$ 更新这 $m$ 只鸟的团结值，用 $w_v$ 更新这 $m$ 只鸟的士气值。使用 $m$ 更新团结值的原因是，这只鸟加入之后，这个位置上就有 $m+1$ 只鸟了，每一只鸟去掉自己之后，这个时刻的士气值都是 $m$。

单点更新我们可以直接 $O(1)$ 操作，但是更新 $m$ 只鸟的操作难道要 $O(m)$ 的暴力更新吗？

显然我们需要一个其他的数据结构去维护这 $n$ 只鸟的士气值和团结值，要求这个数据结构支持删除，插入一个节点，区间更新权值。

我们可以想到平衡树，不会平衡树的可以去翻翻 OI Wiki，这是[模板题]((https://www.luogu.com.cn/problem/P3369))。

这里我的维护方法可能比较清奇，首先使用一棵平衡树维护每一个位置上的鸟的威武值，用来查询上面说到的 $mx$，再使用另外一棵平衡树去维护每一只鸟的最大士气值和团结值。

关于怎么用第二棵平衡树维护每一只鸟的最大士气值和团结值，我的思路是将平衡树节点的权值设为这个节点维护的鸟的编号，修改时直接修改对应编号的鸟的权值，修改直接打懒标记即可。

注意士气值和团结值的最大值都要计算初始时刻，否则只能拿到 $20$ Pts！

## Code

不要问我为什么两棵平衡树一个写的是有旋 Treap，另一个写的是无旋 Treap，问就是我不知道有旋 Treap 的标记什么时候下放。

```c++
/*by qwer6*/
/*略去缺省源和快读快写*/
const int N=30005,M=3e5+5;
int n,t,tot;
int w[N],x[N],y[N],rt1[N+M],rt2[N+M],pos[N];
pii tmp[N+M];
mt19937 ran(838412064);
struct Query{
	int v,x,y;
}q[M];
struct Treap1{
	#define Siz(x) (x==0?0:siz[x])
	#define Mx(x) (x==0?0:mx[x])
	int num,top;
	int val[N],cnt[N],siz[N],st[N],ch[N][2],mx[N];
	unsigned int c[N];
	void New(int &p,int v){
		if(!top)p=++num;
		else p=st[top--];
		val[p]=mx[p]=v,c[p]=ran();
		cnt[p]=siz[p]=1;
		ch[p][0]=ch[p][1]=0;
	}
	void pushup(int p){
		siz[p]=Siz(ch[p][0])+Siz(ch[p][1])+cnt[p];
		mx[p]=max({val[p],Mx(ch[p][0]),Mx(ch[p][1])});
	}
	void ratote(int &p,bool opt){
		int x=ch[p][opt];
		ch[p][opt]=ch[x][opt^1];
		ch[x][opt^1]=p;
		pushup(ch[p][opt]),pushup(ch[x][opt^1]);
		p=x;
	} 
	void insert(int &p,int v){
		if(!p)return New(p,v);
		if(val[p]==v)cnt[p]++;
		else if(v>val[p]){
			insert(ch[p][1],v); 
			if(c[p]>c[ch[p][1]])ratote(p,1);
		}else{
			insert(ch[p][0],v);
			if(c[p]>c[ch[p][0]])ratote(p,0);
		}
		pushup(p);
	}
	void delet(int &p,int v){
		if(!p)return ;
		if(val[p]==v){
			cnt[p]--;
			siz[p]--;
			if(cnt[p])return ;
			st[++top]=p;
			if(ch[p][0]==0&&ch[p][1]==0)return void(p=0);
			if(ch[p][0]==0){
				p=ch[p][1];
				pushup(p);
				return ;
			}
			if(ch[p][1]==0){
				p=ch[p][0];
				pushup(p);
				return ;
			}
			int tmp=p;
			if(c[ch[p][0]]<c[ch[p][1]])ratote(p,0);
			else ratote(p,1);
			pushup(p);
			int now=tmp,pre=p;
			while(ch[now][0]&&ch[now][1]){
				if(c[ch[now][0]]<c[ch[now][1]])ratote(now,0);
				else ratote(now,1);
				pushup(now);
				if(val[ch[pre][0]]==v)ch[pre][0]=now;
				else ch[pre][1]=now;
				pre=now;
				now=tmp;
			}
			if(val[ch[pre][0]]==v)ch[pre][0]=ch[now][0]|ch[now][1];
			else ch[pre][1]=ch[now][0]|ch[now][1];
			pushup(pre);
		}else if(v>val[p]){
			delet(ch[p][1],v);
			pushup(p);
		}else{
			delet(ch[p][0],v);
			pushup(p);
		}	
	}
	#undef Siz
	#undef Mx
}treap1;
struct Treap2{
	#define Siz(x) (x==0?0:siz[x])
	int num,top;
	int val[N],mx1[N],mx2[N],siz[N],tag1[N],tag2[N],st[N],cnt[N],ch[N][2];
	unsigned int c[N];
	void New(int &p,int v){
		if(top)p=st[top--];
		else p=++num;
		val[p]=v,c[p]=ran();
		siz[p]=1,cnt[p]=1;
		tag1[p]=tag2[p]=0;
		ch[p][0]=ch[p][1]=0;
	}
	void pushup(int p){
		siz[p]=Siz(ch[p][0])+Siz(ch[p][1])+cnt[p];
	}
	void Tag(int p,int v1,int v2){
		tomax(mx1[val[p]],v1);
		tomax(mx2[val[p]],v2);
		tomax(tag1[p],v1);
		tomax(tag2[p],v2);
	}
	void pushdown(int p){
		if(ch[p][0])Tag(ch[p][0],tag1[p],tag2[p]);
		if(ch[p][1])Tag(ch[p][1],tag1[p],tag2[p]);
		tag1[p]=tag2[p]=0;
	}
	pii split(int p,int v){
		if(!p)return {0,0};
		pushdown(p);
		if(val[p]<=v){		
			pii tmp=split(ch[p][1],v);
			ch[p][1]=tmp.first;
			pushup(p);
			return {p,tmp.second};
		}else{
			pii tmp=split(ch[p][0],v);
			ch[p][0]=tmp.second;
			pushup(p);
			return {tmp.first,p};
		}
	}
	int merge(int x,int y){
		if(x==0&&y==0)return 0;
		if(x==0)return y;
		if(y==0)return x;
		pushdown(x),pushdown(y);
		if(c[x]<c[y]){
			ch[x][1]=merge(ch[x][1],y);
			pushup(x);
			return x;
		}else{
			ch[y][0]=merge(x,ch[y][0]);
			pushup(y);
			return y;
		}
	}
	int insert(int p,int v){
		pii tmp1=split(p,v-1);
		pii tmp2=split(tmp1.second,v);
		if(tmp2.first!=0)cnt[tmp2.first]++;
		else New(tmp2.first,v);
		return merge(tmp1.first,merge(tmp2.first,tmp2.second));
	}
	int delet(int p,int v){
		pii tmp1=split(p,v-1);
		pii tmp2=split(tmp1.second,v);
		if(tmp2.first)st[++top]=tmp2.first;
		return merge(tmp1.first,tmp2.second);
	}
	void push(int p,bool opt=0){
		if(!p)return ;
		pushdown(p);
		push(ch[p][0],opt),push(ch[p][1],opt);
	}
    #undef Siz
}treap2;
signed main(){
	read(n);
	for(int i=1;i<=n;i++){
		read(w[i]),read(x[i]),read(y[i]);
		tmp[i]={x[i],y[i]};
	}
	read(t);
	for(int i=1;i<=t;i++){
		read(q[i].v),read(q[i].x),read(q[i].y);
		tmp[i+n]={q[i].x,q[i].y};
	}	
	sort(tmp+1,tmp+n+t+1);
	tot=unique(tmp+1,tmp+n+t+1)-tmp-1;	
	for(int i=1,now;i<=n;i++){//注意计算初始时刻的士气值和团结值！
		now=lower_bound(tmp+1,tmp+tot+1,pii{x[i],y[i]})-tmp;
		if(rt1[now]){
			tomax(treap2.mx1[i],treap1.mx[rt1[now]]);
			tomax(treap2.mx2[i],treap1.siz[rt1[now]]);
			treap2.Tag(rt2[now],w[i],treap1.siz[rt1[now]]);
		}
		treap1.insert(rt1[now],w[i]);
		rt2[now]=treap2.insert(rt2[now],i);
		pos[i]=now;
	}
	for(int i=1,now,pre,idx;i<=t;i++){
		idx=q[i].v;
		now=lower_bound(tmp+1,tmp+tot+1,pii{q[i].x,q[i].y})-tmp;
		pre=pos[idx];
		treap1.delet(rt1[pre],w[idx]);
		rt2[pre]=treap2.delet(rt2[pre],idx);
		if(rt1[now]){
			tomax(treap2.mx1[idx],treap1.mx[rt1[now]]);
			tomax(treap2.mx2[idx],treap1.siz[rt1[now]]);
			treap2.Tag(rt2[now],w[idx],treap1.siz[rt1[now]]);
		}
		treap1.insert(rt1[now],w[idx]);
		rt2[now]=treap2.insert(rt2[now],idx);
		pos[idx]=now;
	}
	for(int i=1;i<=tot;i++)
		treap2.push(rt2[i]);
	for(int i=1;i<=n;i++)//注意虽然单个值不会爆 int，但是乘起来非常有可能会爆 int
		write(1ll*treap2.mx1[i]*treap2.mx2[i]),Nxt;
}
```
