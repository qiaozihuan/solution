首先拿到这道题先把 Trie 树建出来，然后考虑这个字符串的长度不长，可以考虑在 Trie 上的每一个节点上挂一棵平衡树维护 k 大值。每次直接暴力修改就可以了，因为字符串长度不长，复杂度是对的。

代码比较好写，就是要注意取出 k 大值之后修改的是根节点到那个字符串的结尾那一条链，不是查询的 s 的那一条。

```cpp
#include<bits/stdc++.h>
using namespace std;
// #define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define N 2000010
int n,q,tot=1,to[N<<1][26];
mt19937 rd(time(0));
struct stu{
	string s;
	int tim;
	friend bool operator<(stu a,stu b){
		if(a.tim!=b.tim){return a.tim>b.tim;}
		else{return a.s<b.s;}
	}
	friend bool operator<=(stu a,stu b){
		if(a.tim!=b.tim){return a.tim>b.tim;}
		else{return a.s<=b.s;}
	}
};
struct fhqtreap{
	int X,Y,Z,tot,rt[N<<2],key[N<<2],l[N<<2],r[N<<2],siz[N<<2];
	stu val[N<<2];
	void pushup(int p){siz[p]=siz[l[p]]+siz[r[p]]+1;}
	void split(int p,stu v,int &x,int &y){
		if(!p){x=0;y=0;return;}
		if(val[p]<=v){x=p;split(r[x],v,r[x],y);}
		else{y=p;split(l[y],v,x,l[y]);}
		pushup(p);
	}
	void _split(int p,stu v,int &x,int &y){
		if(!p){x=0;y=0;return;}
		if(val[p]<v){x=p;_split(r[x],v,r[x],y);}
		else{y=p;_split(l[y],v,x,l[y]);}
		pushup(p);
	}
	int merge(int x,int y){
		if((!x)||(!y)){return x+y;}
		if(key[x]>key[y]){r[x]=merge(r[x],y);pushup(x);return x;}
		else{l[y]=merge(x,l[y]);pushup(y);return y;}
	}
	int newnode(stu v){val[++tot]=v;key[tot]=rd();l[tot]=r[tot]=0;siz[tot]=1;return tot;}
	void add(int id,stu v){
		Z=newnode(v);
		_split(rt[id],v,X,Y);
		rt[id]=merge(merge(X,Z),Y);
	}
	void del(int id,stu v){
		split(rt[id],v,X,Z);
		_split(X,v,X,Y);
		Y=merge(l[Y],r[Y]);
		rt[id]=merge(merge(X,Y),Z);
	}
	stu getval(int id,int rk){
		int RT=rt[id];
		rk=min(rk,siz[RT]);
		while(RT){
			if(rk==(siz[l[RT]]+1)){break;}
			if(rk<=siz[l[RT]]){RT=l[RT];}
			else{rk-=(siz[l[RT]]+1);RT=r[RT];}
		}
		return val[RT];
	}
}mst;
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	cin>>n;
	rep(i,1,n){
		string s;
		cin>>s;
		int x=1;
		mst.add(1,(stu){s,0});
		rep(i,0,(int)(s.size()-1)){
			if(!to[x][s[i]-'a']){to[x][s[i]-'a']=++tot;}
			x=to[x][s[i]-'a'];
			mst.add(x,(stu){s,0});
		}
	}
	cin>>q;
	while(q--){
		string s;
		int k;
		cin>>s>>k;
		int x=1;
		bool fl=0;
		rep(i,0,(int)(s.size()-1)){
			if(!to[x][s[i]-'a']){fl=1;break;}
			x=to[x][s[i]-'a'];
		}
		if(fl){cout<<"404Error\n";continue;}
		stu tmp=mst.getval(x,k);
		cout<<tmp.s<<'\n';
		stu tp=tmp;tp.tim++;
		x=1;
		mst.del(1,tmp);
		mst.add(1,tp);
		rep(i,0,(int)(tmp.s.size()-1)){
			x=to[x][tmp.s[i]-'a'];
			mst.del(x,tmp);
			mst.add(x,tp);
		}
	}
	return 0;
}
```
