因为模拟赛有这个题，所以窝写了一个超级猎奇做法，用时 1.5h+

@[2huk](https://www.luogu.com.cn/user/748509) /bx

---

最后的图是基环森林。

观察 $1$：不会出现两个一模一样的环。

证明：调整法。

![](https://cdn.luogu.com.cn/upload/image_hosting/7c6n0fni.webp)

观察 $2$：因为每个点给出的信息足够长，所以每个点所在的环的样子是唯一确定的。而且自己在走到环上之前经过的东西也是（几乎）唯一确定的。

证明：直接找到后 $2n$ 个字符，kmp 找到最小周期，这就是环的样子。再找到自己的字符串上第一个可以完整接入周期的地方，这就是第一次走到环上的位置。

推论 $1$：所有环一定没有周期。

最终做法：枚举所有点，如果发现自己的环还没有出现过，就把我的环 $C$ 造出来，然后 $C$ 每个不同的开始位置都拉一个点过来顶上。没有就把 `?` 串拉过来。

完成后，有一些**可能**在 $C$ 上的点（比如上面的点 $7$），但是它们不能在 $C$ 上。所以就只能从环上撤下来，多一条边。

操作完成后，所有点都知道了自己的环的样子，以及自己走到环上之前走了什么，所以像 Trie 一样粘上就好了。

至于 Trie 上不存在的节点全都拿 `?` 顶上。如果还有多余的就随便连。

复杂度可以做到 $\Theta(\sum |s| \log \sum |s|)$，不过下面的代码偷懒写了 $\Theta(n^2 \log n)$。

```cpp
#include <bits/stdc++.h>
#define FAST ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
#define TIAO cout << fixed << setprecision(15)
using namespace std;
/*
When we've done it all, Besides,
we've ever given all each other heart and faith
All the morning we will see
As ever, be my love, you'll ever be the one forevermore
oh,and this code is by qqqaaazzz.
*/
int n;
char s[3010][6010];
char F[6010];
int ne[6010];
pair<string,string> my[3010];
const int mod = 998244353;
map<string,vector<int> >mp;
map<string,int>id;
bool in[6010];

pair<string,string> run(int id){
	for(int i=1;i<=2*n;i++)F[i]=s[id][3*n-i+1],ne[i]=0;
	for(int i=2,j=0;i<=2*n;i++){
		while(j&&F[i]!=F[j+1])j=ne[j];
		if(F[i]==F[j+1])++j;
		ne[i]=j;
	}
	int len=2*n-ne[2*n];
	string A,B,E2;
	for(int i=3*n;i>=3*n-len+1;i--)A+=s[id][i];
	int cnt=0;
	for(int i=3*n;i>=1;i--){
		if(s[id][i]!=A[cnt]){
			
			for(int j=i+1;j<=i+A.length();j++)E2+=s[id][j];
			for(int j=1;j<=i;j++)B+=s[id][j];
			return {E2,B};
		}
		cnt=(cnt+1)%A.length();
	}
	for(int j=1;j<=A.length();j++)E2+=s[id][j];
	return {E2,B};
}pair<int,char>final[6010];

vector<int>no;

struct Trie{
	int s[900010][26];
	int CC[900010];
	int idx,root;
	void init(int R){
		for(int i=0;i<=idx;i++){
			for(int j=0;j<26;j++){
				s[i][j]=0;
				CC[i]=0;
			}
		}
		++idx;
		root=idx;
		CC[root]=R;
	}
	void insert(int id,string tt){
		int cur=root;
		int R=0;
		for(auto i : tt){
			if(s[cur][i-'a']==0){
				s[cur][i-'a']=++idx;
			}
			int lst=cur;
			cur=s[cur][i-'a'];
			++R;
			if(R==tt.length()){
				if(CC[cur]==0)CC[cur]=id;
				final[id]={CC[lst],i};
			}
			else{
				if(CC[cur]==0){
					CC[cur]=no.back(),no.pop_back();
					final[CC[cur]]={CC[lst],i};
				}
			}
		}
	}
}tree;

int T[6010];
vector<pair<int,string> > U[6010];
bool cmp(pair<int,string>a,pair<int,string>b){
	return a.second.length()<b.second.length();
}

signed main()
{
	cin>>n;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=3*n;j++){
			cin>>s[i][j];
			if(s[i][j]=='?')break;
		}
	}
	for(int i=1;i<=n;i++){
		if(s[i][1]!='?'){
			my[i]=run(i);
		}
		else{
			my[i]={"",""};
		}
		if(my[i].first=="")no.push_back(i);
		else mp[my[i].first].push_back(i);
	}
	for(auto i : mp){
		if(id[i.first]==0){
			string FFF = i.first;
			for(int j=0;j<FFF.length();j++){
				string CCC = FFF.substr(1)+FFF.substr(0,1);
				for(auto j : mp[FFF]){
					if(my[j].second==""){
						id[FFF]=j;
						break;
					}
				}
				if(id[FFF]==0){
					int K=no.back();
					id[FFF]=K;
					no.pop_back();
					my[K].first=FFF;
				}
				in[id[FFF]]=1;
				FFF=CCC;
			}
		}
	}
	for(int i=1;i<=n;i++){
		if(in[i]==1&&final[i].first==0){
			int cur=i;
			string G=my[i].first;
			
			for(int g=0;g<my[i].first.length();g++){
				string nxt=G.substr(1)+G.substr(0,1);
				final[cur].first=id[nxt];
				final[cur].second=my[i].first[g];
				cur=id[nxt];
				G=nxt;
			}
		}
		else{
			if(s[i][1]=='?')continue;
			
			if(my[i].second.empty()){
				my[i].second=my[i].first.substr(0,1);
				my[i].first=my[i].first.substr(1)+my[i].second;
			}
			T[i]=id[my[i].first];
			reverse(my[i].second.begin(),my[i].second.end());
			U[T[i]].push_back({i,my[i].second});
		}
	}
	for(int i=1;i<=n;i++){
		tree.init(i);
		sort(U[i].begin(),U[i].end(),cmp);
		for(auto j : U[i]){
			tree.insert(j.first,j.second);
		}
	}
	for(int i=1;i<=n;i++){
		if(final[i].first==0)cout<<"a";
		else cout<<final[i].second;
	}
	cout<<"\n";
	for(int i=1;i<=n;i++){
		if(final[i].first==0)cout<<"1"<<" ";
		else cout<<final[i].first<<" ";
	}
	return 0;
}
```
