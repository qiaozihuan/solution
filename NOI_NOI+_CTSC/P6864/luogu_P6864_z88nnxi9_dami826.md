无矩阵做法，仅需线段树即可。

注意到题目中的括号序列能够等价为树，操作 1 就是给当前根节点加一个儿子，操作 2 就是给当前根节点加一个父亲并使其成为新根节点。不难注意到这样操作得到的树一定是形如一条链上挂着许多叶子的“鱼骨形”的东西。

那么在这个树形态下答案是什么呢？不难发现匹配的子段一定是树上相邻的几个兄弟。这个数量是好求的，设 $i$ 号点有 $s_i$ 个儿子，答案就是 $\sum s_i \cdot (s_i+1)= \sum s_i^2+s_i$。

考虑直接用线段树维护每个非叶子节点的儿子数量之和（代码中的 `sum`）以及儿子数量的平方和（代码中的 `sum2`），操作 1 是单点修改，操作 2 则是在线段树末尾新建一个值为 $1$ 的节点。

此时已经可以通过 Subtask 4，考虑操作 3。

不难注意到操作 3 其实只会撤销或恢复一个操作 1 和操作 2。操作 1 是简单的单点修改，此处不再赘述。考虑撤销一个操作 2，其实就是将这个点删除，同时将这个点上的所有连边都连向它的非叶子儿子，即线段树上它的前驱。（也可以理解为合并两个节点）我们维护每个节点在**不考虑合并的情况下**的儿子数量（代码中的 `val`）、此时被合并到的节点编号（代码中的 `fa`）、最远合并进每个点来的点编号（代码中的 `maxn`），此时每一次 3 操作都可以转化为若干次区修，具体请见代码。

特别提醒：父亲的儿子数量是包括非叶子儿子的，在向非叶子儿子合并以及分离时记得 $+1$ 或 $-1$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define OK puts("OK");
using namespace std;
int n,cnt,fa[200010];
struct opt{
	int op,x,pre;
	bool type;
}s[200010];
struct node{
	int sum,sum2,fa,lazyfa,val,maxn,lazymx;
};
struct segment_tree{
	node tree[800010];
	void pushup(int index){
		tree[index].sum=tree[index<<1].sum+tree[index<<1|1].sum;
		tree[index].sum2=tree[index<<1].sum2+tree[index<<1|1].sum2;
		tree[index].val=tree[index<<1].val+tree[index<<1|1].val;
	}
	void pushdown(int index){
		if(tree[index].lazyfa){
			tree[index<<1].fa=tree[index<<1].lazyfa=tree[index<<1|1].fa=tree[index<<1|1].lazyfa=tree[index].lazyfa;
			tree[index].lazyfa=0;
		}
		if(tree[index].lazymx){
			tree[index<<1].maxn=tree[index<<1].lazymx=tree[index<<1|1].maxn=tree[index<<1|1].lazymx=tree[index].lazymx;
			tree[index].lazymx=0;
		}
	}
	void update(int g,int x,int left,int right,int index){
		if(g<left||right<g){
			return;
		}
		if(left==right){
			tree[index].sum+=x;
			tree[index].sum2=tree[index].sum*tree[index].sum;
			return;
		}
		int mid=(left+right)>>1;
		pushdown(index);
		update(g,x,left,mid,index<<1);
		update(g,x,mid+1,right,index<<1|1);
		pushup(index);
	}
	void updatefa(int gleft,int gright,int x,int left,int right,int index){
		if(gright<left||right<gleft){
			return;
		}
		if(gleft<=left&&right<=gright){
			tree[index].fa=x;
			tree[index].lazyfa=x;
			return;
		}
		int mid=(left+right)>>1;
		pushdown(index);
		updatefa(gleft,gright,x,left,mid,index<<1);
		updatefa(gleft,gright,x,mid+1,right,index<<1|1);
		pushup(index);
	}
	void updatemx(int gleft,int gright,int x,int left,int right,int index){
		if(gright<left||right<gleft){
			return;
		}
		if(gleft<=left&&right<=gright){
			tree[index].maxn=x;
			tree[index].lazymx=x;
			return;
		}
		int mid=(left+right)>>1;
		pushdown(index);
		updatemx(gleft,gright,x,left,mid,index<<1);
		updatemx(gleft,gright,x,mid+1,right,index<<1|1);
		pushup(index);
	}
	void updatev(int g,int x,int left,int right,int index){
		if(g<left||right<g){
			return;
		}
		if(left==right){
			tree[index].val+=x;
			return;
		}
		int mid=(left+right)>>1;
		pushdown(index);
		updatev(g,x,left,mid,index<<1);
		updatev(g,x,mid+1,right,index<<1|1);
		pushup(index);
	}
	int search(int g,int left,int right,int index){
		if(g<left||right<g){
			return 0;
		}
		if(left==right){
			return tree[index].sum;
		}
		int mid=(left+right)>>1;
		pushdown(index);
		return search(g,left,mid,index<<1)+search(g,mid+1,right,index<<1|1);
	}
	int searchfa(int g,int left,int right,int index){
		if(g<left||right<g){
			return 0;
		}
		if(left==right){
			return tree[index].fa;
		}
		int mid=(left+right)>>1;
		pushdown(index);
		return searchfa(g,left,mid,index<<1)+searchfa(g,mid+1,right,index<<1|1);
	}
	int searchmx(int g,int left,int right,int index){
		if(g<left||right<g){
			return 0;
		}
		if(left==right){
			return tree[index].maxn;
		}
		int mid=(left+right)>>1;
		pushdown(index);
		return searchmx(g,left,mid,index<<1)+searchmx(g,mid+1,right,index<<1|1);
	}
	int searchv(int gleft,int gright,int left,int right,int index){
		if(gright<left||right<gleft){
			return 0;
		}
		if(gleft<=left&&right<=gright){
			return tree[index].val;
		}
		int mid=(left+right)>>1;
		pushdown(index);
		return searchv(gleft,gright,left,mid,index<<1)+searchv(gleft,gright,mid+1,right,index<<1|1);
	}
}tr;
int find(int x){
	fa[x]=tr.searchfa(x,1,n+1,1);
	if(fa[x]==x){
		return x;
	}
	fa[x]=find(fa[x]);
	return fa[x];
}
signed main(){
	scanf("%lld",&n);
	for(int i=1;i<=n*4;i++){
		tr.tree[i]={0,0,0,0,0};
	}
	tr.update(1,1,1,n+1,1);
	cnt++;
	fa[1]=1;
	tr.updatefa(1,1,1,1,n+1,1);
	tr.updatev(1,1,1,n+1,1);
	tr.updatemx(1,1,1,1,n+1,1);
	for(int i=1;i<=n;i++){
		scanf("%lld",&s[i].op);
		if(s[i].op==1){
			int fx=find(cnt);
			tr.update(fx,1,1,n+1,1);
			tr.updatev(cnt,1,1,n+1,1);
			s[i].x=cnt;
		}
		else{
			if(s[i].op==2){
				cnt++;
				tr.update(cnt,1,1,n+1,1);
				fa[cnt]=cnt;
				tr.updatemx(cnt,cnt,cnt,1,n+1,1);
				tr.updatefa(cnt,cnt,cnt,1,n+1,1);
				tr.updatev(cnt,1,1,n+1,1);
				s[i].x=cnt;
			}
			else{
				int u;
				scanf("%lld",&u);
				if(s[u].op==3){
					s[i].type=!s[u].type;
					u=s[u].pre;
				}
				else{
					s[i].type=0;
				}
				s[i].pre=u;
				s[i].x=s[u].x;
				if(s[u].op==1){
					if(s[i].type==0){
						tr.updatev(s[i].x,-1,1,n+1,1);
						int fx=find(s[i].x);
						tr.update(fx,-1,1,n+1,1);
					}
					else{
						tr.updatev(s[i].x,1,1,n+1,1);
						int fx=find(s[i].x);
						tr.update(fx,1,1,n+1,1);
					}
				}
				else{
					if(s[i].type==0){
						fa[s[i].x]=find(s[i].x-1);
						tr.updatefa(s[i].x,s[i].x,fa[s[i].x],1,n+1,1);
						int mxt=tr.searchmx(s[i].x,1,n+1,1);
						tr.updatemx(fa[s[i].x],s[i].x-1,mxt,1,n+1,1);
						int tmp=tr.search(s[i].x,1,n+1,1);
						tr.update(fa[s[i].x],tmp-1,1,n+1,1);
						tr.update(s[i].x,-tmp,1,n+1,1);
					}
					else{
						int fx=find(s[i].x);
						fa[s[i].x]=s[i].x;
						int mxt=tr.searchmx(fx,1,n+1,1);
						tr.updatefa(s[i].x,mxt,s[i].x,1,n+1,1);
						tr.updatemx(fx,s[i].x-1,s[i].x-1,1,n+1,1);
						int tmp=tr.searchv(fx,s[i].x-1,1,n+1,1)-tr.search(fx,1,n+1,1)-(s[i].x-fx-1);
						tr.update(fx,tmp,1,n+1,1);
						tr.update(s[i].x,-tmp+1,1,n+1,1);
					}
				}
			}
		}
		printf("%lld\n",(tr.tree[1].sum+tr.tree[1].sum2)/2);
	}
	return 0;
}
```
