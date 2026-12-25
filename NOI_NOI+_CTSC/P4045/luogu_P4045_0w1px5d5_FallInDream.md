# [JSOI2009]密码题解

## 说明

下文出现的**字符串**均指由**小写英文字母**组成的字符串。

## 题目大意

给出 $n$（$n\leq 10$）个长度由小写英文字母不超过 $10$ 的字符串，要求求出包含这 $n$ 字符串的长度为 $L$（$L \leq 25$）的字符串数量，若该数量不超过 $42$ 则应按字典序输出所有可能的情况。

## 解法讲解

对于该题，可以看出属于字符串相关的计数问题，对于一个字符串包含多个字符串（即一个字符串匹配多个字符串）的问题，我们通常考虑使用 AC 自动机求解，对于计数问题，则可以考虑 DP。

考虑对于 $n$ 个字符串建立 AC 自动机，在其上进行 DP，现需要求出满足条件的数量，观察到需要满足的条件为**包含所有的 $n$ 个字符串**，且 $n \leq 10$，考虑状压 DP，对于 AC 自动机上的每个节点，设 $f_{s,i}$ 表示走到该节点，此时已经走过的长度为 $i$，包含的字符串状态为 $s$ 的字符串数量，则可以得到状态转移方程：$f_{s \cup t,i+1} \gets f_{s,i}$，此处表示为 AC 自动机上一条边对应的转移，$t$ 表示到达该节点后则包含的字符串集，则答案为 $\sum f_{S,L}$，$S$ 为 $n$ 个字符串的集合。

最后考虑预处理和求所有的字符串。预处理依靠 AC 自动机在处理 fail 时，将每一个节点可以包含的字符串集合依照 fail 树下放。求所有字符串则是记录对于每一个 $f_{s,i}$ 它转移来自哪里，同时记录该次转移的分支（即转移的是所有小写英文字母中的哪个），若答案不超过 $42$ 则用 DFS 回溯即可。

## 代码


::::info[代码较长]

```
#include<bits/stdc++.h>
#define il inline

constexpr int N=10,L=25;
using ll=long long;
using namespace std;

class ACAM{
	bool St;
	struct ff;
	struct gg;
	struct Node{
		Node *fail,*s[26];
		ll S,f[1<<N][L+5];//S为当前节点包含的字符串集合
		bool vis[1<<N][L+5];
		vector<gg> lst[1<<N][L+5];//记录上一个
		Node(){
			S=0;
			fail=nullptr;
			for(ll i=0;i<26;++i) s[i]=nullptr;
		}
	};
	struct ff{
		Node *p;
		ll s,l;
	};
	struct gg{
		ff fff;
		ll i;
	}; 
	Node *root,*root0;
	void get_ans(ff nw,string s[],ll &cnt,ll nw_len,ll len){//回溯求所有情况
		for(auto j:nw.p->lst[nw.s][nw.l]){
			ll lst_cnt=cnt;
			get_ans(j.fff,s,cnt,nw_len+1,len);
			if(nw_len==len){
				s[cnt]+=((char)(j.i+'a'));
				++cnt;
			}
			else{
				for(ll k=lst_cnt;k<cnt;++k){
					s[k]+=((char)(j.i+'a'));
				}
			}
		}
	}
public:
	ACAM(){clear();}
	void clear(){
		root=new Node;
		root0=new Node;
		root->fail=root0;
		for(ll i=0;i<26;++i) root0->s[i]=root;
	}
	void insert(string &x,ll k){
		Node *p=root;
		ll len=x.length(),u;
		for(ll i=0;i<len;++i){
			u=x[i]-'a';
			if(p->s[u]==nullptr) p->s[u]=new Node;
			p=p->s[u];
		}
		p->S|=(1<<(k-1));
	}
	void get_fail(){
		queue<Node*> q;
		q.push(root);
		while(!q.empty()){
			Node *p=q.front();
			q.pop();
			p->S|=p->fail->S;
			for(ll i=0;i<26;++i){
				if(p->s[i]!=nullptr){
					p->s[i]->fail=p->fail->s[i];
					q.push(p->s[i]);
				}
				else p->s[i]=p->fail->s[i];
			}
		}
	}
	void dp(ll len,ll Sn){
		queue<ff> q;
		vector<ff> g;
		q.push((ff){root,0,0});
		root->f[0][0]=1;
		while(!q.empty()){
			ff kkk=q.front();
			q.pop();
			if((kkk.p)->vis[kkk.s][kkk.l]){
				continue;
			}
			(kkk.p)->vis[kkk.s][kkk.l]=1;
			if((kkk.p)->f[kkk.s][kkk.l]>42){//避免空间过大
				(kkk.p)->lst[kkk.s][kkk.l].clear();
				(kkk.p)->lst[kkk.s][kkk.l].shrink_to_fit();
			}
			if(kkk.l==len){
				if(kkk.s==Sn) g.push_back(kkk);//存储所有满足条件的状态
				continue;//dp的状态边界
			}
			for(ll i=0;i<26;++i){
				(kkk.p)->s[i]->f[kkk.s|(kkk.p)->s[i]->S][kkk.l+1]+=(kkk.p)->f[kkk.s][kkk.l];
				(kkk.p)->s[i]->lst[kkk.s|(kkk.p)->s[i]->S][kkk.l+1].push_back((gg){kkk,i});
				q.push((ff){(kkk.p)->s[i],(kkk.s|(kkk.p)->s[i]->S),kkk.l+1});
			}
		}
		ll ret=0;
		vector<string> ans;
		for(auto i:g){
			ret+=(i.p->f[i.s][i.l]);//统计答案
		}
		cout<<ret<<"\n";
		if(ret>42) return;
		string nw[42];
		for(auto i:g){
			for(ll j=0;j<42;++j) nw[j].clear();
			ll cnt=0;
			get_ans(i,nw,cnt,1ll,len);
			for(ll j=0;j<cnt;++j) ans.push_back(nw[j]);
		}
		sort(ans.begin(),ans.end());//按字典序排序
		for(auto i:ans) cout<<i<<"\n";
	}
};

ll len,n,f[L+5][1<<N][N+5];
string t[N+5];
ACAM tr;

int main(){
	cin>>len>>n;
	for(ll i=1;i<=n;++i){
		cin>>t[i];
		tr.insert(t[i],i);
	}
	tr.get_fail();
	tr.dp(len,(1<<n)-1);
	return 0;
}
```

::::
