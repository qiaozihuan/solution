没什么难点，但是有坑，到目前为止仅有不到 $5$ 个人一次性通过。

::::error[一种错误的解法]

找到重心，然后以重心为根做树哈希，找出现奇数次的哈希值看看是不是超过 $2$ 个，不超过 $2$ 个再去递归，否则就不可能具有对称轴。

::::

接下来我们将以举反例的形式来将以上做法完善成正解。

::::info[Question 1]

真的只需要找重心就可以了吗？

::::

::::success[Answer 1]

Hack：

![](https://cdn.luogu.com.cn/upload/image_hosting/8w2xx404.png)

注意到对称轴还有可能在两个重心所相连的边上。

一种解决方法是：我们可以将两个重心的边拆掉，在新加一个点把两个重心连起来，把这个点作为重心即可。

::::

::::info[Question 2]

“找出现奇数次的哈希值，不超过 $2$ 个再去递归，否则不行”是否正确？

::::

::::success[Answer 2]

我们必然需要找出现奇数次的哈希值进行递归，但是递归的个数边界似乎有一定的问题。

仔细读一下题：如果我们将边绘制为直线段，则任意两条边**只能在公共端点处重合**，不能在其他地方相交。

如下这种情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/vu2crrdd.png)

其实是不行的。即我们发现：对于重心的情况，个数边界是 $2$；反之，为 $1$。

::::

::::info[code]

```cpp
const ull standard=mt19937(time(NULL))();
constexpr int N=1e4+5;char col[N];
inline ull H(ull x)noexcept{return x^=standard,x^=x<<13,x^=x>>7,x^=x<<17,x^=standard;}
inline vector<ull>get_hash(const vector<int>*e,const int n,const int root){
	vector<ull>has(n+1);
	auto dfs=[&](auto&self,int u,int fa)->void{
		has[u]=H(col[u]);
		for(auto v:e[u]){
			if(v==fa)continue;
			self(self,v,u);
			has[u]+=H(has[v]);
		}
	};dfs(dfs,root,-1);
	return has;
};
inline pair<int,int>get_center(const vector<int>*e,const int n){
	vector<int>siz(n+1),ans;
	auto dfs=[&](auto&self,int u,int fa)->void{
		int wei=0;siz[u]=1;
		for(auto v:e[u]){
			if(v==fa)continue;
			self(self,v,u);
			wei=max(wei,siz[v]);
			siz[u]+=siz[v];
		}
		wei=max(wei,n-siz[u]);
		if(wei<=(n>>1))ans.emplace_back(u);
	};dfs(dfs,1,-1);
	if(ans.empty())ans.emplace_back(0);
	if(ans.size()==1)return make_pair(ans[0],ans[0]);
	else return make_pair(ans[0],ans[1]);
};
#define add(u,v) e[u].emplace_back(v),e[v].emplace_back(u)
vector<int>e[N];
vector<ull>has;
int n;
inline bool dfs(int u,int fa,int lim){
	vector<pair<ull,int> >ha,c;
	for(auto v:e[u])if(v!=fa)ha.emplace_back(make_pair(has[v],v));
	if(ha.empty())return true;
	sort(ha.begin(),ha.end());
	for(auto it=ha.begin();it!=ha.end();){
		int k=0;auto st=*it;
		while(st.first==(it->first)&&it!=ha.end())++it,++k;
		if(k&1)c.emplace_back(*prev(it));
	}
	if(c.empty())return true;
	if((int)c.size()>lim)return false;
	if(c.size()==1)return dfs(c[0].second,u,1);
	if(c.size()==2)return dfs(c[0].second,u,1)&dfs(c[1].second,u,1);
	return false;
}
inline void solve(int x)
{
	cin>>n;for(int i=1;i<=n;++i)cin>>col[i];
	for(int i=1,u,v;i<n;++i)cin>>u>>v,add(u,v);
	pair<int,int>p=get_center(e,n);
	if(p.first!=p.second){
		for(auto it=e[p.first ].begin();it!=e[p.first ].end();++it)if(p.second==*it){
			e[p.first ].erase(it);break;
		}
		for(auto it=e[p.second].begin();it!=e[p.second].end();++it)if(p.first ==*it){
			e[p.second].erase(it);break;
		}
		col[++n]='1',add(n,p.first),add(n,p.second);
		p.first=p.second=n;
	}
	has=get_hash(e,n,p.first);
	cout<<"Case #"<<x<<": "<<(dfs(p.first,0,2)?"SYMMETRIC\n":"NOT SYMMETRIC\n");
	for(int i=1;i<=n;++i)e[i].clear();
}
int main(){
	int T;
	cin>>T;
	for(int i=1;i<=T;++i)solve(i); 
	
	return 0;
}
```

::::
