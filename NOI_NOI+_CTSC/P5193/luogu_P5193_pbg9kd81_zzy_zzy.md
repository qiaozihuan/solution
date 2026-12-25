### 前言
再也不敢写 KD-Tree 了，调出十万个错误。
### 解法
首先要明白，在曼哈顿距离不好处理时，可以考虑将其换成切比雪夫距离。你也可以理解成将坐标系旋转四十五度。

转完后会发现，一个炸弹会被另一个引爆，本质上就是这个炸弹落在以另一个炸弹为中心的正方形内部，且正方形边长已经告诉你了，并且引爆关系还是双向的。这就启发我们枚举每个点，向一个正方形内的所有点在并查集中建边，最后的答案就是并查集中连通块的个数了。

考虑如何让一个点向矩阵内的所有点在并查集中连边呢？使用 KD-Tree，对于每个节点维护一个懒标记，用于修改矩阵完全包含当前矩阵时，这时我们可以直接将枚举的那个点和懒标记所标记的点并在一起。最后的时候再遍历一遍 KD-Tree，将懒标记下传就行了（就是将这个节点的懒标记与儿子的懒标记合并）。处理完完全包含的情况，剩下几种情况应该不是什么难事。
### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
struct dian{
	int x,y,id;
}A[100010];
struct jz{
	int zx,zy,yx,yy;  //分别表示左上角的横、纵坐标，右下角的横、纵坐标
	bool friend operator<(jz a,jz b){  //表示 a 包含于 b
		if(b.zx<=a.zx&&b.zy>=a.zy&&b.yx>=a.yx&&b.yy<=a.yy)return 1;
		return 0;
	}
	bool friend operator!=(jz a,jz b){  //表示 a 与 b 不相交
		if(a.yx<b.zx||a.yy>b.zy||b.yx<a.zx||b.yy>a.zy)return 1;
		return 0;
	}
};
struct node{
	int dai,tag,ls,rs,daix,daiy;
	jz lim;
}tree[100010];
int tot=0;
void push_up(int p){
	tree[p].lim.zx=min(tree[tree[p].ls].lim.zx,min(tree[tree[p].rs].lim.zx,tree[p].daix));
	tree[p].lim.yx=max(tree[tree[p].ls].lim.yx,max(tree[tree[p].rs].lim.yx,tree[p].daix));
	tree[p].lim.yy=min(tree[tree[p].ls].lim.yy,min(tree[tree[p].rs].lim.yy,tree[p].daiy));
	tree[p].lim.zy=max(tree[tree[p].ls].lim.zy,max(tree[tree[p].rs].lim.zy,tree[p].daiy));
}
bool cmp1(dian a,dian b){
	return a.x<b.x;
}
bool cmp2(dian a,dian b){
	return a.y<b.y;
}
void build(int &p,int l,int r,bool c){
	if(l>r)return;
	p=++tot;
	if(l==r){
		tree[p].lim={A[l].x,A[l].y,A[l].x,A[l].y};
		tree[p].dai=A[l].id;
		return;
	}
	if(c){
		sort(A+l,A+r+1,cmp1);
	}
	else sort(A+l,A+r+1,cmp2);
	int mid=(l+r)>>1;
	tree[p].dai=A[mid].id;
	tree[p].daix=A[mid].x,tree[p].daiy=A[mid].y;
	build(tree[p].ls,l,mid-1,c^1);
	build(tree[p].rs,mid+1,r,c^1);
	push_up(p);
}
int fa[100010];
int find(int x){
	if(fa[x]==x)return x;
	return fa[x]=find(fa[x]);
}
void merge(int x,int y){
	if(!x||!y)return;
	x=find(x),y=find(y);
	if(x!=y)fa[x]=y;
}
void change(int p,jz fu,int dd){
	if(tree[p].lim!=fu)return;
	if(tree[p].lim<fu){
		if(!tree[p].tag){
			merge(dd,tree[p].dai);
			tree[p].tag=dd;
		}
		else merge(tree[p].tag,dd);
		return;
	}
	if((jz){tree[p].daix,tree[p].daiy,tree[p].daix,tree[p].daiy}<fu){
		merge(tree[p].dai,dd);
	}
	if(tree[p].ls)change(tree[p].ls,fu,dd);
	if(tree[p].rs)change(tree[p].rs,fu,dd);
}
int Cnt[100010];

int main(){
	int n,c;
	cin>>n>>c;
	for(int i=1;i<=n;i++){
		int x,y;
		cin>>x>>y;
		A[i].x=x+y,A[i].y=x-y;
		A[i].id=i;
		fa[i]=i;
	}
	int rt;
	tree[0].lim.zx=2e9,tree[0].lim.yy=2e9,tree[0].lim.zy=-2e9,tree[0].lim.yx=-2e9;
	build(rt,1,n,0);
	for(int i=1;i<=n;i++){
		change(rt,{A[i].x-c,A[i].y+c,A[i].x+c,A[i].y-c},A[i].id);
	}
	for(int i=1;i<=n;i++){
		if(tree[i].ls){
			if(!tree[tree[i].ls].tag){
				merge(tree[tree[i].ls].dai,tree[i].tag);
				tree[tree[i].ls].tag=tree[i].tag;
			}
			else merge(tree[tree[i].ls].tag,tree[i].tag);
		}
		if(tree[i].rs){
			if(!tree[tree[i].rs].tag){
				merge(tree[tree[i].rs].dai,tree[i].tag);
				tree[tree[i].rs].tag=tree[i].tag;
			}
			else merge(tree[tree[i].rs].tag,tree[i].tag);
		}
	}
	int cnt=0,maxn=0;
	for(int i=1;i<=n;i++){
		if(find(i)==i)cnt++;
		Cnt[find(i)]++;
		maxn=max(maxn,Cnt[find(i)]);
	}
	cout<<cnt;
	return 0;
}
```
