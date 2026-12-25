**[P9968 [THUPC 2024 初赛] 二进制](https://www.luogu.com.cn/problem/P9968)**

更新  
2023/12/23 时间复杂度不是 $O(n\log_2^2 n)$，是 $O(n\log_2 n)$。  
2024/2/24 更改了时间复杂度分析。
- - -

可见删除的长度为 $\log_2 x$，可以暴力删除。   
然后对于二进制位数相同的数字一起处理。

用可求排名、加入删除的数据结构，对于一个字符，维护：
- 初始不变的 字符 最初的标号
- 以这个字符为结尾在当前长度下的值

当然还要有查找，用可求极值、加入删除的数据结构找到该值可删除的最靠前的位置。

我赛时前者用了 `pb_ds` 的 `tree`，后者用 `set`，果不其然，寄了（甚至不做特殊处理还会 MLE）。
~~LOJ 上就能过，是机子太拉了。~~

常数主要问题在于一百万个 `set`，换成可删除堆就快得起飞。还要改的话可以把 `tree` 换成链表+树状数组。

算法流程：
- 对于不同位数的删除分组
- 初始遍历一遍字符，更新值，把位置扔堆里
- 删数时，把删掉的数从堆中删除。
- 然后还要更新后面长度个字符，记得先清除以前的在堆中的记录

之前的数的堆会乱，但不用管它（`set` 还会 MLE...）。  
对了，堆要开到 $2^{\lceil \log_2 N \rceil}$。

初次建 `tree`、每层进行重构都是 $O(n\log_2 n)$。总共会更改 $O(n)$ 次单个位置，每次更改 $O(\log_2 n)$。  
总时间复杂度 $O(n\log_2 n)$。

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
using namespace std;
using namespace __gnu_pbds;
const int N=1100000;
struct Ch{
	int id,c;//初始排名 字符
	mutable int s;//以该字符为结尾的值
	bool operator()(const Ch &a,const Ch &b)const{
		return a.id<b.id;
	}
};tree<Ch, null_type, Ch, rb_tree_tag, tree_order_statistics_node_update> t;//pb_ds 的 tree
struct del_queue{//可删除堆
	priority_queue<int,vector<int>,greater<int> > q,d;
	void push(int x){q.push(x);}
	void erase(int x){d.push(x);}
	int size(){return q.size()-d.size();}
	int top(){
		while(!d.empty()&&q.top()==d.top()) q.pop(),d.pop();
		return q.top();
	}
};
del_queue del[N];
int n;
string str;

signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>str;
	for(int i=0;i<n;++i) t.insert({i,str[i]-'0',0});
	for(int lg=0;lg<=__lg(n);++lg){
		int S=(1<<(lg+1))-1,sum=0;
		for(auto &x:t)
			del[sum=x.s=((sum<<1)|x.c)&S].push(x.id);
		for(int i=1<<(lg),ed=i<<1;i<ed&&i<=n;++i)
			if(del[i].size()==0) cout<<"-1 0\n";
			else{
				int pm=t.order_of_key({del[i].top(),0,0});//查找该元素的排名，从0开始
				auto itr=++t.find_by_order(pm),itl=t.find_by_order(pm-lg);//查找该排名对应的元素迭代器，从0开始
				cout<<t.order_of_key(*itl)+1<<' '<<del[i].size()<<'\n';/////////
				for(;itl!=itr;itl=t.erase(itl)) del[itl->s].erase(itl->id);
				if(itr==t.begin()) sum=0;//继承前面的值
				else sum=(--itl)->s;
				for(int j=1;j<=lg&&itr!=t.end();++j,++itr)
					del[itr->s].erase(itr->id),//记得删掉以前的记录
					del[sum=itr->s=((sum<<1)|itr->c)&S].push(itr->id);
			}
	}
}
```
