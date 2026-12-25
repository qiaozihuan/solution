非常抱歉本题写了假算题解，现在补一下正确做法 qwq。

假算原来用的是线段树直接维护子树的最大时间连续段，这个在合并的时候时间不连续，会出现维护的起始时间断开的情况，这时就会比答案大了。

现在让时间连续，用线段树合并，直接在时间上维护信息：

$col,end,start,issame$ 分别代表最后覆盖的颜色，最后一次覆盖的时间，起始覆盖时间和这一段是否除无操作时间外相同。

发现这个信息很明显可以 $\mathcal{O}(1)$ 合并，所以直接维护即可，不用维护出来后用线段树二分。

给出线段树部分代码：

```cpp
#define pri pair<int,int>
#define mkp make_pair
const int N=2e6+5;
struct Node{
	pri col;//上一个有颜色的时间，颜色 
	int stt;//起始连续段
	bool isall;//是否除了 0操作都是同色 
	Node operator +(const Node&o)const{
		if(!o.col.second&&!col.second)return (Node){mkp(0,0),0,1};
		if(!o.col.second)return (Node){col,stt,isall};
		if(!col.second)return o;
		Node c=(Node){o.col,o.stt,isall&&o.isall};
		if(col.second==o.col.second&&o.isall)c.stt=stt;
		if(col.second!=o.col.second)c.isall=0;
		return c;
	}
};
namespace sgt{
	Node t[N<<3];
	int totn=0,son[N<<3][2];
#define ls(x) son[x][0]
#define rs(x) son[x][1]
#define mid ((l+r)>>1)
	Node NewNode(){return (Node){mkp(0,0),0,1};}
	void pushup(int o){t[o]=t[ls(o)]+t[rs(o)];}
	int ins(int o,int l,int r,int pos,int col){
		if(!o)t[o=++totn]=NewNode();
		if(l==r){
			t[o]=(Node){mkp(pos,col),pos,1};
			return o;
		}
		if(pos<=mid)ls(o)=ins(ls(o),l,mid,pos,col);
		else rs(o)=ins(rs(o),mid+1,r,pos,col);
		pushup(o);
		return o; 
	}
	int merge(int x,int y,int l,int r){
		if(!x||!y)return x|y;
		ls(x)=merge(ls(x),ls(y),l,mid);
		rs(x)=merge(rs(x),rs(y),mid+1,r);
		pushup(x);
		return x;
	}
	Node query(int o,int l,int r,int lt,int rt){
		if(!o)return NewNode();
		if(l>=lt&&r<=rt)return t[o];
		if(rt<=mid)return query(ls(o),l,mid,lt,rt);
		if(lt>mid)return query(rs(o),mid+1,r,lt,rt);
		return query(ls(o),l,mid,lt,mid)+query(rs(o),mid+1,r,mid+1,rt);
	}
#undef ls
#undef rs
#undef mid
}
```
