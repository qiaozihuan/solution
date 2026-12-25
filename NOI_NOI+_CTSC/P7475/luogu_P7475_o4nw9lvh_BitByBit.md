题意：给定一个字典 $U$，再给你一个字符串 $s$ 和整数 $x$，求 $U$ 中以 $s$ 为前缀的字符串中，按使用次数排名第 $x$ 大的字符串。若以 $s$ 为前缀的字符串不足 $x$ 个则取最后一个。然后使这个字符串的使用次数增加 $1$。

看到字符串、前缀这样的东西考虑全部塞到一个字典树里面。要找相同前缀中第 $x$ 大的，还要修改，想到字典树上每个节点维护一颗平衡树。这样每次查询只要在字典树上对应前缀里找第 $x$ 大的，修改对应节点到根路径上的每个节点的平衡树。注意到每次查询节点到根的链长度之和等于 $\sum |s|$，所以复杂度是 $\Theta(\log n \times \sum |s|)$ 的。

这里平衡树写的是 WBLT。
```
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
using lll=__int128;
using uint=unsigned int;
using ull=unsigned long long;
constexpr int inf=INT_MAX>>1;
constexpr ll infll=LLONG_MAX>>1;
#define fi first
#define se second
#define endl '\n'
#define ainline inline __attribute__((always_inline))
#define start_mtest\
	int tcnt;\
	cin>>tcnt;\
	for(int tcase=1;tcase<=tcnt;tcase++)[&]()->void\
	{
#define end_mtest\
	}();
#ifndef __WBLT__
#define __WBLT__
namespace wblt
{
	constexpr double alpha=0.292;
	template<typename val_t,typename cmp_t=less<val_t>>
	struct tree
	{
		cmp_t cmp;
		struct node_t
		{
			node_t *son[2];
			int size;
			val_t val;
			node_t()
			{
				son[0]=son[1]=nullptr;
				size=0;
				val=val_t();
			}
			node_t(val_t v)
			{
				son[0]=son[1]=nullptr;
				size=1;
				val=v;
			}
		};
		using ptr=node_t*;
		ptr root;
		tree():cmp{}
		{
			root=nullptr;
		}
		~tree()
		{
			clear();
		}
		void clear()
		{
			if(root!=nullptr)
			{
				del_tree(root);
				root=nullptr;
			}
		}
		void del_tree(ptr &x)
		{
			if(x->son[0]!=nullptr)del_tree(x->son[0]);
			if(x->son[1]!=nullptr)del_tree(x->son[1]);
			delete x;
			x=nullptr;
		}
		bool empty()
		{
			return root==nullptr;
		}
		int size()
		{
			if(root==nullptr)return 0;
			return root->size;
		}
		void push_up(ptr x)
		{
			x->size=x->son[0]->size+x->son[1]->size;
			x->val=x->son[1]->val;
		}
		ptr _merge(ptr x,ptr y)
		{
			ptr z=new node_t();
			z->son[0]=x;
			z->son[1]=y;
			push_up(z);
			return z;
		}
		pair<ptr,ptr>_split(ptr &x)
		{
			ptr y=x->son[0],z=x->son[1];
			delete x;
			x=nullptr;
			return {y,z};
		}
		void rotate(ptr &x,bool r)
		{
			auto[a,b]=_split(x);
			if(r)
			{
				auto[c,d]=_split(b);
				x=_merge(_merge(a,c),d);
			}
			else
			{
				auto[c,d]=_split(a);
				x=_merge(c,_merge(d,b));
			}
		}
		bool unbalanced(ptr x,ptr y)
		{
			return y->size<alpha*(x->size+y->size);
		}
		bool need_double_rotation(ptr x,bool r)
		{
			return x->son[!r]->size>x->size/(2-alpha);
		}
		void balance(ptr &x)
		{
			if(x->size==1)return;
			bool r=x->son[1]->size>x->son[0]->size;
			if(!unbalanced(x->son[r],x->son[!r]))return;
			if(x->son[r]->size>1&&need_double_rotation(x->son[r],r))rotate(x->son[r],!r);
			rotate(x,r);
		}
		ptr _build(val_t *Arr,int l,int r)
		{
			if(l==r)return new node_t(Arr[l]);
			int mid=(l+r)>>1;
			return _merge(_build(Arr,l,mid),_build(Arr,mid+1,r));
		}
		void build(val_t *Arr,int l,int r)
		{
			clear();
			root=_build(Arr,l,r);
		}
		ptr merge(ptr x,ptr y)
		{
			if(x==nullptr)return y;
			if(y==nullptr)return x;
			if(unbalanced(x,y))
			{
				auto[a,b]=_split(x);
				ptr z=_merge(a,merge(b,y));
				balance(z);
				return z;
			}
			else if(unbalanced(y,x))
			{
				auto[a,b]=_split(y);
				ptr z=_merge(merge(x,a),b);
				balance(z);
				return z;
			}
			else return _merge(x,y);
		}
		pair<ptr,ptr>split(ptr x,int k)
		{
			if(x==nullptr)return {nullptr,nullptr};
			if(!k)return {nullptr,x};
			if(k==x->size)return {x,nullptr};
			auto[a,b]=_split(x);
			if(k<=a->size)
			{
				auto[c,d]=split(a,k);
				return {c,merge(d,b)};
			}
			else
			{
				auto[c,d]=split(b,k-a->size);
				return {merge(a,c),d};
			}
		}
		ptr insert(ptr &x,val_t v)
		{
			if(x==nullptr)return x=new node_t(v);
			if(x->size==1)
			{
				bool r=!cmp(v,x->val);
				x->son[r]=new node_t(v);
				x->son[!r]=new node_t(x->val);
				push_up(x);
				return x->son[r];
			}
			bool r=cmp(x->son[0]->val,v);
			ptr res=insert(x->son[r],v);
			push_up(x);
			balance(x);
			return res;
		}
		ptr insert(val_t v)
		{
			return insert(root,v);
		}
		bool erase(ptr &x,val_t v)
		{
			if(x==nullptr)return 0;
			if(x->size==1)
			{
				if(x->val==v)
				{
					delete x;
					x=nullptr;
					return 1;
				}
				return 0;
			}
			bool r=cmp(x->son[0]->val,v);
			bool res=erase(x->son[r],v);
			if(x->son[r]==nullptr)
			{
				ptr tmp=x->son[!r];
				delete x;
				x=tmp;
			}
			else
			{
				push_up(x);
				balance(x);
			}
			return res;
		}
		bool erase(val_t v)
		{
			return erase(root,v);
		}
		void get_seq(vector<val_t>&V,ptr x)
		{
			if(x->size==1)return V.push_back(x->val),[]{}();
			get_seq(V,x->son[0]);
			get_seq(V,x->son[1]);
		}
		vector<val_t>seq()
		{
			vector<val_t>V;
			if(root!=nullptr)get_seq(V,root);
			return V;
		}
		ptr find(val_t v)
		{
			ptr x=root;
			if(x==nullptr)return nullptr;
			int res=0;
			while(x->size>1)
				if(cmp(x->son[0]->val,v))x=x->son[1];
				else x=x->son[0];
			if(x->val==v)return x;
			else return nullptr;
		}
		int find_rank(val_t v)
		{
			ptr x=root;
			if(x==nullptr)return 0;
			int res=0;
			while(x->size>1)
				if(cmp(x->son[0]->val,v))res+=x->son[0]->size,x=x->son[1];
				else x=x->son[0];
			if(cmp(x->val,v))res++;
			return res;
		}
		ptr find_kth(int k)
		{
			ptr x=root;
			while(x->size>1)
				if(x->son[0]->size>=k)x=x->son[0];
				else k-=x->son[0]->size,x=x->son[1];
			return x;
		}
		ptr find_prev(val_t v)
		{
			return find_kth(find_rank(v));
		}
		ptr find_next(val_t v)
		{
			ptr x=root;
			while(x->size>1)
				if(x->son[0]->val>v)x=x->son[0];
				else x=x->son[1];
			return x;
		}
		void join(tree &T)
		{
			root=merge(root,T.root);
			T.root=nullptr;
		}
		void heuristic_union(tree &T)
		{
			if(T.size()>size())swap(root,T.root);
			for(auto i:T.seq())
				insert(i);
			T.clear();
		}
	};
}
#endif
struct trie
{
	struct node_t
	{
		node_t *son[26];
		struct cmp_t
		{
			bool operator()(const pair<int,string>&x,const pair<int,string>&y)const
			{
				return x.fi==y.fi?x.se<y.se:x.fi>y.fi;
			}
		};
		wblt::tree<pair<int,string>,cmp_t>T;
		node_t()
		{
			fill(son,son+26,nullptr);
		}
	};
	using ptr=node_t*;
	ptr root;
	trie()
	{
		root=new node_t();
	}
	void insert(const string &S)
	{
		ptr x=root;
		for(char ch:S)
		{
			if(!x->son[ch-97])x->son[ch-97]=new node_t();
			x=x->son[ch-97];
			x->T.insert({0,S});
		}
	}
	ptr find(const string &S)
	{
		ptr x=root;
		for(char ch:S)
		{
			x=x->son[ch-97];
			if(!x)return nullptr;
		}
		return x;
	}
	void update(int y,const string &S)
	{
		ptr x=root;
		for(char ch:S)
		{
			x=x->son[ch-97];
			x->T.erase({y,S});
			x->T.insert({y+1,S});
		}
	}
};
int n,q;
trie Trie;
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		string S;
		cin>>S;
		Trie.insert(S);
	}
	cin>>q;
	while(q--)
	{
		string S,A;int x,y;
		cin>>S>>x;
		trie::ptr p=Trie.find(S);
		if(p==nullptr)
		{
			cout<<"404Error\n";
			continue;
		}
		if(p->T.size()<x)tie(y,A)=p->T.find_kth(p->T.size())->val;
		else tie(y,A)=p->T.find_kth(x)->val;
		cout<<A<<endl;
		Trie.update(y,A);
	}
	return 0;
}
```
