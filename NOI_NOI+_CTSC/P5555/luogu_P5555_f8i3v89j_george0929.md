#### 题意

题面太毒瘤了。

给定两个小写字母字符串 $S,T$，求：

1. 两个字符串的最长公共回文子串。

2. 本质不同的最长公共回文子串个数。

#### 题解

我是奶龙。

把 $S$ 和 $T$ 拼到一起建立 PAM，中间间隔**两个**不同且不在字符集中的字符，这样能保证不存在跨过两个串的回文串。

考虑统计回文串出现次数的过程，然后 PAM 新加入节点时，当前节点在 fail 树到根链上的所有回文串都会在这个位置出现一次。

所以直接线段树合并记录 PAM 每个节点的出现位置集合，然后枚举节点，如果这个节点所对回文串在两个串中都有出现，则更新答案。

写完通过后才发现根本不用线段树合并，因为我们无需知道具体出现位置，只关心出现位置在哪个串即可，所以每个点额外维护两个变量表示是否在 $S,T$ 中出现过，然后递推上去也能做。

我是奶龙。

贴一个线段树合并的代码吧。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct sgtnode{
	int ls,rs,v;
}t[32000005];int tot,N,L1,R1,L2,R2;
void pushup(int p){
	t[p].v=t[t[p].ls].v|t[t[p].rs].v;
}
void add(int &p,int l,int r,int pos){
	if(!p) p=++tot;
	if(l==r){
		t[p].v=1;
		return;
	}
	int mid=(l+r)/2;
	if(mid>=pos) add(t[p].ls,l,mid,pos);
	else add(t[p].rs,mid+1,r,pos);
	pushup(p);
}
int merge(int a,int b,int l,int r){
	if(!a||!b) return a+b;
	if(l==r){
		t[a].v|=t[b].v;
		return a;
	}
	int mid=(l+r)/2;
	t[a].ls=merge(t[a].ls,t[b].ls,l,mid);
	t[a].rs=merge(t[a].rs,t[b].rs,mid+1,r);
	pushup(a);
	return a;
}
bool qry(int p,int l,int r,int ql,int qr){
	if(!t[p].v) return 0;
	if(ql<=l&&r<=qr) return t[p].v;
	int mid=(l+r)/2,res=0;
	if(mid>=ql) res|=qry(t[p].ls,l,mid,ql,qr);
	if(res) return res;
	if(mid<qr) res|=qry(t[p].rs,mid+1,r,ql,qr);
	return res;
}
struct PAM{
	int s[600005],n;
	int ch[600005][26],fail[600005],len[600005];
	int tot,lst;
	vector<int> V[600005];
	int rt[600005];
	void init(){
		tot=1;
		len[0]=0,len[1]=-1;
		fail[0]=1;
		lst=1;
	}
	int getfail(int x,int i){
//		cout<<x<<"\n";
		while(i-len[x]-1<1||s[i]!=s[i-len[x]-1]){
//			cout<<i<<" "<<i-len[x]-1<<"\n";
//			cout<<s[2]<<" "<<s[1]<<"\n"; 
			x=fail[x];
//			cout<<x<<"\n";
		}
//		cout<<"---\n";
		return x;
	}
	void insert(int c){
		c-='a';
		s[++n]=c;
		int x=getfail(lst,n);
		if(!ch[x][c]){
			++tot;
			fail[tot]=ch[getfail(fail[x],n)][c];
			ch[x][c]=tot;
//			cout<<"fail::"<<x<<"\n";
			len[tot]=len[x]+2;
		}
		lst=ch[x][c];
//		cout<<lst<<" "<<n<<"\n"; 
		add(rt[lst],1,N,n); 
	}
	int mx=0,cnt=0;
	void dfs(int u){
//		cout<<u<<" len : "<<len[u]<<"\n";
		if(qry(rt[u],1,N,L1,R1)&&qry(rt[u],1,N,L2,R2)){
			if(len[u]>mx){
				mx=len[u];
				cnt=1;
			}else if(len[u]==mx) cnt++;
		}
		for(int v:V[u]){
			dfs(v);
			rt[u]=merge(rt[u],rt[v],1,N); 
		}
	}
	void solve(){
		for(int i=0;i<=tot;i++){
			if(i!=1) V[fail[i]].push_back(i);
		}
		dfs(1);
	}
}T;
int main(){
	T.init();
	int n,m;
	string s,t;
	cin>>n>>m>>s>>t;
	N=n+m+2,L1=1,R1=n,L2=n+3,R2=n+m+2;
	for(int i=1;i<=n;i++){
		T.insert(s[i-1]);
	}
	T.insert('#');
	T.insert('$');
	for(int i=1;i<=m;i++){
		T.insert(t[i-1]);
	}
	T.solve();
	cout<<T.mx<<" "<<T.cnt<<"\n";
	return 0; 
}
```
