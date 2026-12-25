### Preface  
提供一个没有在题解区中被提到的小清新做法。  
### Problem  

给定 $N$ 个单词和 $Q$ 个模板，一个模板由一个 `*` 和一些小写字母组成。一个模板覆盖了一个单词当且仅当将 `*` 替换为任意字母后，模板和单词能够完全重合。对于每个模板，求出它能够覆盖多少个单词。

对于 $40\%$ 的数据，$1\le N,Q\le 10^3$；  
对于 $100\%$ 的数据，$1\le N,Q\le 10^5$。

### Solution  
容易发现一个模版 $t$ 能覆盖一个单词 $s$ 当且仅当 $t$ 的前半部分（被星号隔开的）为 $s$ 的前缀，而后半部分为 $s$ 的后缀。  

将单词们按字典序排序后，对于一个字符串 $p$，所有满足有前缀为 $p$ 的字符串形成一个区间，证明可以放到字典树上证明。  

回到原问题，我们先对单词们正向排序再反向排序，可以获得两个值 $(x,y)$，分别为在两次排序当中的排名，我们再把模版正反掰开，对于有前后缀为模版的单词们分别可以二分出两个范围：$[l1,r1],[l2,r2]$，表示在两次排名中的合法排名范围。  

那么这个问题现在被转化成了二维数点问题，但是由于我们还有一个长度的限制，所以实际上是三维数点，点数和矩形数量都是 $O(n)$ 的。  

最终时间复杂度为 $O(n\log^2n+(\sum |s|)\log n)$。

实现用了哈希表实现二维树状数组，常数稍大。  

超美丽代码：  
```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define fir first
#define sec second
#define mp make_pair
#define ull unsigned long long
using namespace std;
using namespace __gnu_pbds;
const int N=1e5+10;
const int M=3e6+10;
int n,q,ans[N],x[N],y[N];
struct str{string s;int id;}a[N],b[N];
struct Qry{int l1,r1,l2,r2,id;}Q[N];
bool cmp1(str a,str b){
	string x=a.s;string y=b.s;
	for(int i=0;i<min(x.size(),y.size());i++)
		if(x[i]!=y[i])return x[i]<y[i];
	if(x.size()!=y.size())return x.size()<y.size();
	else return false;
}
bool cmp2(str a,str b){
	string x=a.s;string y=b.s;
	reverse(x.begin(),x.end());reverse(y.begin(),y.end());
	for(int i=0;i<min(x.size(),y.size());i++)
		if(x[i]!=y[i])return x[i]<y[i];
	if(x.size()!=y.size())return x.size()<y.size();
	else return false;
}
bool cmp3(str a,str b){return a.s.size()>b.s.size();};
int lcp(string s,string t,int op){
	if(op){reverse(s.begin(),s.end());reverse(t.begin(),t.end());}
	for(int i=0;i<min(s.size(),t.size());i++)if(s[i]!=t[i]){return i;}
	return min(s.size(),t.size());
}
gp_hash_table <int,int> t[N];
int lowbit(int x){return x&-x;}
void update(gp_hash_table <int,int> &t,int x,int y){while(x<=n){t[x]+=y;x+=lowbit(x);}}
int query(gp_hash_table <int,int> &t,int x){int res=0;while(x){res+=t[x];x-=lowbit(x);}return res;}
void add(int x,int y,int z){while(x<=n){update(t[x],y,z);x+=lowbit(x);}}
int ask(int x,int l,int r){
	if(l>r)return 0;
	int res=0;while(x){
		res+=query(t[x],r)-query(t[x],l-1);
		x-=lowbit(x);
	}return res;
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i].s,a[i].id=i;
	for(int i=1;i<=q;i++)cin>>b[i].s,Q[i].id=b[i].id=i;
	sort(a+1,a+1+n,cmp1);
	for(int i=1;i<=n;i++)x[a[i].id]=i;
	for(int i=1;i<=q;i++){
		str tmp=b[i];
		for(int j=0;j<tmp.s.size();j++){
			if(tmp.s[j]=='*'){
				tmp.s=tmp.s.substr(0,j);
				break;
			}
		}
		int l=lower_bound(a+1,a+1+n,tmp,cmp1)-a;
		int L=l,R=n+1;
		while(L<R){
			int mid=(L+R)>>1;
			if(lcp(tmp.s,a[mid].s,0)!=tmp.s.size())R=mid;
			else L=mid+1;
		}
		int r=L-1;
		Q[i].l1=l,Q[i].r1=r;
	}
	sort(a+1,a+1+n,cmp2);
	for(int i=1;i<=n;i++)y[a[i].id]=i;
	for(int i=1;i<=q;i++){
		str tmp=b[i];
		for(int j=0;j<tmp.s.size();j++){
			if(tmp.s[j]=='*'){
				if(j==tmp.s.size()-1)tmp.s="";
				else tmp.s=tmp.s.substr(j+1,tmp.s.size()-j-1);
			break;}
		}
		int l=lower_bound(a+1,a+1+n,tmp,cmp2)-a;
		int L=l,R=n+1;
		while(L<R){
			int mid=(L+R)>>1;
			if(lcp(tmp.s,a[mid].s,1)!=tmp.s.size())R=mid;
			else L=mid+1;
		}
		int r=L-1;
		Q[i].l2=l,Q[i].r2=r;
	}
	sort(a+1,a+1+n,cmp3);sort(b+1,b+1+q,cmp3);
	for(int i=1,j=1;i<=q;i++){
		while(j<=n&&a[j].s.size()+1>=b[i].s.size())
			add(x[a[j].id],y[a[j].id],1),j++;
		if(Q[b[i].id].l1>Q[b[i].id].r1)continue;
		ans[b[i].id]=ask(Q[b[i].id].r1,Q[b[i].id].l2,Q[b[i].id].r2)-
		ask(Q[b[i].id].l1-1,Q[b[i].id].l2,Q[b[i].id].r2);
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<"\n";
	return 0;
}
```
