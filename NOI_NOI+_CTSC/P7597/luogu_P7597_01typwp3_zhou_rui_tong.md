## 题目大意
通过询问两点的距离和某点的子树集合，确定每一个点的父亲。

## 分析
预处理深度，通过询问 $1$ 与 $i$ 的距离，得到 $deep_i$。

对于节点 $i$，那么他的儿子 $v$ 就会满足 $deep_v=deep_i+1$，于是可以靠这个关系找到每个点的儿子。

于是有了一个朴素算法，询问每个点的子树，找出有哪些 $j$ 满足 $deep_j=deep_i+1$。

很显然，这会超。

发现若 $i$ 的子树已知，如果恰剩一个儿子还没询问，则可以用 $i$ 的集合减去其他儿子的集合。

实现上可以用一个标记数组，$i$ 的集合先打 $1$，其他儿子的集合打上 $0$，剩下为 $1$ 的即为未求儿子的集合。

那么，剩下哪个儿子最优，可以想到重儿子，因为重儿子的子树集合最庞大。

那么怎么找重儿子。

不妨随机一个点，他在重儿子内有一定的概率。

假设随机的节点为 $u$，那么只需在儿子 $v$，中找到 $u,v$ 距离为 $deep_u-deep_v$ 的儿子，这个儿子就可以假定为重儿子。

那么，处理好这一层，就可以递归求他的儿子。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
mt19937 rd(time(0));
int n,d[5005],h,m,f[5005];
bool p[5005];
vector<int> s[5005];
void aa(int x){
	if(s[x].empty())return ;
	int u=rd()%s[x].size();
	for(int i=0;i<s[x].size();i++){
		if(d[s[x][i]]==d[x]+1){
			cout<<"? 1 "<<s[x][i]<<" "<<s[x][u]<<"\n";
			cout.flush();
			cin>>h;
			if(h==d[s[x][u]]-d[s[x][i]]){
				u=i;
				break;
			}
		}
	}
	for(int i=0;i<s[x].size();i++)p[s[x][i]]=1;
	for(int i=0;i<s[x].size();i++){
		if(i!=u&&d[s[x][i]]==d[x]+1){
			f[s[x][i]]=x;
			cout<<"? 2 "<<s[x][i]<<"\n";
			cout.flush();
			cin>>m;
			for(int j=1;j<=m;j++){
				cin>>h;
				p[h]=0;
				if(h!=s[x][i])s[s[x][i]].push_back(h);
			}
		}
	}
	f[s[x][u]]=x;
	for(int i=0;i<s[x].size();i++){
		if(p[s[x][i]]&&s[x][i]!=s[x][u])s[s[x][u]].push_back(s[x][i]);
		p[s[x][i]]=0;
	}
	for(int i=0;i<s[x].size();i++){
		if(d[s[x][i]]==d[x]+1)aa(s[x][i]);
	}
	return ;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n;
	for(int i=2;i<=n;i++){
		cout<<"? 1 1 "<<i<<"\n";
		cout.flush();
		cin>>d[i];
		s[1].push_back(i);
	}
	aa(1);
	cout<<"! ";
	for(int i=2;i<=n;i++)cout<<f[i]<<" ";
	cout<<"\n";
	cout.flush(); 
	return 0;
}
```
