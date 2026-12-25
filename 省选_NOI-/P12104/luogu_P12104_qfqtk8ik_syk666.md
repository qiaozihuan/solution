贪心自底向上进行匹配，我们想办法构造每个匹配颜色都相同。

定义 $x$ 的匹配为 $match_x$。

假设我当前匹配是 $x\leftrightarrow match_x$，那么我肯定想把与 $x$ 相同的颜色 $x'$ 与 $match_x$ 交换位置，然后 $match_x$ 现在动不了了，继续把 ${match_x}'$（即颜色相同的另一个点）交换到其对面。

只有两种情况，一种是构成一个环，即：

$$1\leftrightarrow 2 ,2\leftrightarrow 3,3\leftrightarrow 4 \dots n\leftrightarrow 1$$

那我们把末尾 $1$ 交换到 $2$，把前面的 $2$ 交换到倒数第二个位置，依次类推。

就是第二个位置开始，首尾匹配。

第二种情况，即两边不构成一个环（找不到匹配）：

$1,1\leftrightarrow 2 ,2\leftrightarrow 3,3\leftrightarrow 4\dots n-1\leftrightarrow n,n$

我们有 $2\times n$ 个数，但只需要 $n-1$ 对就行了。直接把所有 $2$ 都扔出去，然后转化为情况一即可。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=8e5+5;
vector<int> v[N];


int n;
int c[N];
int pos1[N],pos2[N];

int match[N];
bool vis[N];

vector<pair<int,int> >ans;

vector<int> tmp;
vector<int> tmp2;

void dfs(int x,int f){
	for(int node:v[x]){
		if(node==f) continue;
		dfs(node,x);
	}
	if(f&&!match[x]&&!match[f]){
		match[x]=f;
		match[f]=x;
	}
}

void doit(int x,int f){
	for(int node:v[x]){
		if(node==f) continue;
		dfs(node,x);
	}
	
}

int get_o(int x){
	int col=c[x];
	if(pos1[col]!=x) return pos1[col];
	if(pos2[col]!=x) return pos2[col];
}
void find(int x){
	tmp.push_back(x);
	if(!match[x]) return ;
	else{
		tmp.push_back(match[x]);
		find(get_o(match[x]));
	}
}
void find2(int x){
	if(vis[x]) return ;
	vis[x]=true;
	tmp.push_back(x);
	vis[match[x]]=true;
	tmp.push_back(match[x]);
	find2(get_o(match[x]));
}
void solve(){
	cin>>n;
	ans.clear();
	for(int i=1;i<=n*2;i++){
		v[i].clear();
		pos1[i]=pos2[i]=0;
		match[i]=0;
		vis[i]=0;
	}
	
	for(int i=1;i<=2*n;i++){
		cin>>c[i];
		if(!pos1[c[i]]) pos1[c[i]]=i;
		else pos2[c[i]]=i;
	}
	
	for(int i=1;i<=2*n-1;i++){
		int x,y;
		cin>>x>>y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	
	dfs(1,0);
//	for(int x=1;x<=2*n;x++)
//		cout<<"x="<<x<<" ma="<<match[x]<<endl;
	for(int x=1;x<=2*n;x++){
		if(vis[x]) continue;
		if(!match[x]){
			tmp.clear();
			tmp.push_back(x);
			find(get_o(x));
			
			for(int y:tmp) vis[y]=true;
			
			if(tmp.size()==2) continue;
			if(tmp.size()==4) ans.push_back({tmp[0],tmp[2]});
			else{
				ans.push_back({tmp[0],tmp[2]});
				ans.push_back({tmp[3],tmp.back()});
				
				tmp2.clear();
				for(int i=3;i<=tmp.size()-2;i++)
					tmp2.push_back(tmp[i]);
				
				for(int i=1,j=tmp2.size()-1;i<j;i++,j--)
					ans.push_back({tmp2[i],tmp2[j]});
				
			}
		}
	}
	
	for(int x=1;x<=2*n;x++){
		if(vis[x]) continue;
		tmp.clear();
		find2(x);
		
		tmp2.clear();
		for(int x:tmp){
			tmp2.push_back(x);
		}
		for(int i=1,j=tmp2.size()-1;i<j;i++,j--)
			ans.push_back({tmp2[i],tmp2[j]});
	}	
	cout<<ans.size()<<endl;
	for(auto[x,y]:ans)
		cout<<x<<" "<<y<<endl;
}
int main(){
	int T=1;
    scanf("%d",&T);
	while(T--) solve();
	return 0;
}
/*
1
4
4 3 1 3 2 4 1 2
1 2
3 1
3 4
5 1
5 6
2 7
2 8
*/
```
