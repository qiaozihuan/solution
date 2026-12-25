我们发现，进行一次位置为 $(x,y)$ 的操作，只对第 $x$ 行的元素及最后一列的元素有影响。于是考虑对**每一行（不包括最后一列）**和**最后一列**分别维护。

对于最后一列，发现其要维护的只有删除一个数及从尾部插入一个数的操作。使用平衡树维护即可。

对于每一行（不包括最后一列）的元素，我们分为两类：

- 该元素本身就在这一行（即不是从最后一列过来的）。我们发现这部分的元素每一行最初只有 $m-1$ 个，不会再增多，且全部集中在这一行的最左侧。我们使用动态开点线段树，维护删去元素以及查询每一行从左到右第 $k$ 个未被删去的元素的操作。另外，我们还需要记录每一行的此类元素的个数，用于判断一个元素是否属于此类。

- 该元素是从最后一列过来的。发现这种元素总共不超过 $q$ 个，且全部集中在这一行（除最后一列）的最右侧。发现仍然只要维护删除一个数及从尾部插入一个数的操作，每行开一个平衡树维护即可。

以上所有操作的时间复杂度均为 $O(n\log n)$。

代码如下（平衡树采用 fhq-treap）：


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct nd{
	int ls,rs,sz,val,pr;
};
struct nd1{
	int ls,rs,sum;
};
struct balance_tree{//平衡树部分 
	vector<nd> f;
	int cnt,rt;
	int nw(int x){
		if(!cnt) f.push_back(nd());
		int u=++cnt;
		if(!rt) rt=u;
		f.push_back({0,0,1,x,rand()});
		return u;
	}
	void push_up(int s){
		f[s].sz=f[f[s].ls].sz+f[f[s].rs].sz+1;
	}
	pair<int,int> sp(int s,int k){
		if(!s) return {0,0};
		if(k<=f[f[s].ls].sz){
			int u,v;
			tie(u,v)=sp(f[s].ls,k);
			f[s].ls=v;
			push_up(s);
			return {u,s};
		}
		else{
			int u,v;
			tie(u,v)=sp(f[s].rs,k-f[f[s].ls].sz-1);
			f[s].rs=u;
			push_up(s);
			return {s,v};
		}
	}
	int mer(int x,int y){
		if(!x) return y;
		if(!y) return x;
		if(f[x].pr<f[y].pr){
			f[x].rs=mer(f[x].rs,y);
			push_up(x);
			return x;
		}
		else{
			f[y].ls=mer(x,f[y].ls);
			push_up(y);
			return y;
		}
	}
	void ins(int x){
		int u=nw(x);
		if(rt!=u) rt=mer(rt,u);
	}
	int get_num(int k){
		int u,v,v1,v2;
		tie(u,v)=sp(rt,k);
		tie(v1,v2)=sp(u,k-1);
		int res=f[v2].val;
		rt=mer(mer(v1,v2),v);
		return res;	
	}
	void del(int k){
		int u,v,v1,v2;
		tie(u,v)=sp(rt,k);
		tie(v1,v2)=sp(u,k-1);
		rt=mer(v1,v);
	}
}t,ts[300010];
struct segment_tree{//动态开点线段树部分 
	nd1 f[12000010];
	//每次操作调用一次 get_pos 函数和一次 add 函数
	//每次调用至多增加 log n 个节点（log n<=20），则两次至多增加 40 个节点
	// f 要至少开到 40*q
	int cnt;
	void ch(int &u,int le,int ri,int k){
		if(!u) u=++cnt;
		f[u].sum+=(ri-le+1)*k;
	}
	void push_up(int u){
		f[u].sum=f[f[u].ls].sum+f[f[u].rs].sum;
	}
	void add(int &u,int le,int ri,int x){
		if(!u) u=++cnt;
		if(le==ri){
			ch(u,le,ri,1);
			return ;
		}
		int mid=(le+ri)/2;
		if(x<=mid) add(f[u].ls,le,mid,x);
		if(x>mid) add(f[u].rs,mid+1,ri,x);
		push_up(u);
		return ;
	}
	int get_pos(int &u,int le,int ri,int k){
		if(!u) u=++cnt;
		if(le==ri){
			return le;
		}
		int mid=(le+ri)/2;
		if((mid-le+1)-f[f[u].ls].sum>=k) return get_pos(f[u].ls,le,mid,k);
		return get_pos(f[u].rs,mid+1,ri,k-((mid-le+1)-f[f[u].ls].sum));
	}
}r;
int rt[300010];
int n,m,q,s[300010];
// s[i] 记录每一行（除最后一列） 中从最后一列过来的元素数量 
int ret(int x,int y){ 
	return (x-1)*m+y;
}
signed main(){
	srand(time(0));
	scanf("%lld%lld%lld",&n,&m,&q);
	for(int i=1;i<=n;i++){
		int u=ret(i,m);
		t.ins(u);
	}
	while(q--){
		int x,y;
		scanf("%lld%lld",&x,&y);
		if(y==m){//在最后一列 
			int u=t.get_num(x);
			t.del(x);
			t.ins(u);
			printf("%lld\n",u);
		}
		else{
			if(y<=m-1-s[x]){//该行原有元素 
				int u=ret(x,0);
				int w=r.get_pos(rt[x],1,m-1,y);
				u+=w;
				printf("%lld\n",u);
				r.add(rt[x],1,m-1,w);
				int v=t.get_num(x);
				t.del(x);
				t.ins(u);
				ts[x].ins(v);
				s[x]++;
			}
			else{//从最后一列过来的元素 
				int pos=y-(m-1-s[x]);
				int u=ts[x].get_num(pos);
				ts[x].del(pos);
				printf("%lld\n",u);
				int v=t.get_num(x);
				t.del(x);
				ts[x].ins(v);
				t.ins(u);
			}
		}
	}
}
```
