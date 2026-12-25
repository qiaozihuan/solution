题外话：模拟赛做到这个了基本会了然后脑残写了树套树而不是主席树错失了场紫的机会，还有卡空间真的素质低吧（

好像是最优解？

本文中视 $n,m$ 同阶。

有一个极其显然的离线做法：对 $h$ 扫描线，设区间内第一个存在的点为 $p$，查询 $(p,r]$ 内与前一个存在的元素颜色不同的元素个数，显然它加一就是答案。

考虑把这个做法转成在线。考虑对 $h$ 维护一个单调栈，每次从尾部插入一个点 $x$ 的时候弹出的所有元素以及最后的栈顶元素就是有机会成为它前一个存在的元素。显然这些元素的总和是 $O(n)$ 的。对于每一个有机会成为它前一个存在的元素 $y$，它能够贡献到的 $h$ 就是 $[\max(h_x,h_y),h_z)$（$z$ 表示按 $h$ 排序下一个有机会成为前一个存在的元素），能够贡献到的下标显然是 $x$。

现在直接上树套树就可以做到时间 $O(n \log n \log V)$，空间 $O(n \log V)$。（平衡树应该可以去掉这个 $\log$ 但我不会写）

考虑优化，注意到信息可差分，可以把矩形加矩形查变成单修矩形查，又因为下标只会从末尾插入，再把下标一维变成主席树维护，第 $i$ 棵值域线段树维护的是前 $i$ 个下标的信息，树的下标对应的是 $h$，每次在第 $r$ 棵树和第 $p$ 棵树的 $[1,x]$ 之和之间差分一下再加一就是答案，时空复杂度均为 $O(n \log V)$。

会有一些卡空间，可以每次插入的时候把所有同下标的修改放在一起改，同时没用的节点可以及时回收。

```cpp
#include<bits/stdc++.h>
using namespace std;
int read(){
	int x=0;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<3)+(x<<1)+ch-'0';
		ch=getchar();
	}
	return x;
}
void write(int x){
	if(x>9){
		write(x/10);
	}
	putchar(x%10+'0');
}
int n,m,k,h[500010],s[500010],lst,rt[500010],ppnum;
vector<int> v;
struct node{
	int val,ls,rs;
};
struct segment_tree2{
	node tree[22000010];
	int pnum;
	int update(int g,int x,int l,int r,int id){
//		printf("update %d %d %d %d %d\n",g,x,l,r,id);
		int p;
		if(id>ppnum){
			p=id;
		}
		else{
			p=++pnum;
		}
		tree[p]=tree[id];
		tree[p].val+=x;
		if(l!=r){
			int mid=(l+r)>>1;
			if(g<=mid){
				tree[p].ls=update(g,x,l,mid,tree[p].ls);
			}
			else{
				tree[p].rs=update(g,x,mid+1,r,tree[p].rs);
			}
		}
		return p;
	}
	int search(int gl,int gr,int l,int r,int id){
		if(gl<=l&&r<=gr){
			return tree[id].val;
		}
		int mid=(l+r)>>1;
		int res=0;
		if(gl<=mid&&tree[id].ls){
			res+=search(gl,gr,l,mid,tree[id].ls);
		}
		if(gr>mid&&tree[id].rs){
			res+=search(gl,gr,mid+1,r,tree[id].rs);
		}
		return res;
	}
}tr;
struct segment_tree3{
	int tree[1000010];
	void pushup(int id,int mid){
		tree[id]=min(tree[mid<<1],tree[mid<<1|1]);
	}
	void build(int l,int r,int id){
		if(l==r){
			tree[id]=1e9;
			return;
		}
		int mid=(l+r)>>1;
		build(l,mid,mid<<1);
		build(mid+1,r,mid<<1|1);
		pushup(id,mid);
	}
	void update(int g,int x,int l,int r,int id){
		if(g<l||r<g){
			return;
		}
		if(l==r){
			tree[id]=x;
			return;
		}
		int mid=(l+r)>>1;
		update(g,x,l,mid,mid<<1);
		update(g,x,mid+1,r,mid<<1|1); 
		pushup(id,mid);
	}
	int search(int gl,int gr,int x,int l,int r,int id){
		if(gr<l||r<gl||tree[id]>x){
			return 1e9;
		}
		if(l==r){
			return l;
		}
		int mid=(l+r)>>1;
		int res=search(gl,gr,x,l,mid,mid<<1);
		if(res!=1e9){
			return res;
		}
		return search(gl,gr,x,mid+1,r,mid<<1|1); 
	}
}tr2;
vector<pair<int,int> > mp;
void add(int x){
	mp.clear();
//	printf("add %d\n",x);
	int pre=1e9+1;
	rt[x]=rt[x-1];
	ppnum=tr.pnum;
	while(!v.empty()&&h[v.back()]>=h[x]){
		if(s[v.back()]!=s[x]){
			mp.emplace_back((pair<int,int>){h[v.back()],1});
			if(pre<=1e9){
				mp.emplace_back((pair<int,int>){pre,-1});
			}
		}
		pre=h[v.back()];
		v.pop_back();
	}
	if(!v.empty()&&s[v.back()]!=s[x]){
		mp.emplace_back((pair<int,int>){h[x],1});
		if(pre<=1e9){
			mp.emplace_back((pair<int,int>){pre,-1});
		}
	}
	sort(mp.begin(),mp.end());
	int nowv=0,nowp=-1;
	for(int i=0;i<mp.size();i++){
		if(nowp!=mp[i].first){
			if(nowv){
				rt[x]=tr.update(nowp,nowv,1,1e9,rt[x]);
			}
			nowp=mp[i].first;
			nowv=0;
		}
		nowv+=mp[i].second;
	}
	if(nowp!=-1&&nowv){
		rt[x]=tr.update(nowp,nowv,1,1e9,rt[x]);
	}
	v.emplace_back(x);
	tr2.update(x,h[x],1,5e5,1);
}
int query(int l,int r,int x){
	int pos=tr2.search(l,r,x,1,5e5,1);
	if(pos==1e9){
		return 0;
	}
//	printf("pos %d search %d %d %d %d %d\n",pos,pos+1,r,x,tr.search(1,x,1,1e9,rt[r]),tr.search(1,x,1,1e9,rt[pos]));
	return tr.search(1,x,1,1e9,rt[r])-tr.search(1,x,1,1e9,rt[pos])+1;
}
signed main(){
//	freopen("sunflower.in","r",stdin);
//	freopen("sunflower.out","w",stdout);
	n=read();
	m=read();
	k=read();
	for(int i=1;i<=n;i++){
		h[i]=read();
	}
	for(int i=1;i<=n;i++){
		s[i]=read();
	}
	rt[0]=1;
	tr.pnum=1;
	tr2.build(1,5e5,1);
	for(int i=1;i<=n;i++){
		add(i);
	}
	for(int i=1;i<=m;i++){
		int op,x,y,z;
		op=read();
		x=read()^(lst*k);
		y=read()^(lst*k);
		if(op==1){
			z=read()^(lst*k);
			lst=query(x,y,z);
			write(lst);
			putchar('\n');
		}
		else{
			n++;
			h[n]=x;
			s[n]=y;
			add(n);
		}
	}
	return 0;
}
```
