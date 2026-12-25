# 思路：

这里给一种 **`set`** 的做法，先建一颗 `Trie`，里面每一个节点塞一个 `set`，`set` 里面塞一个 `pair<int,string>`，`first` 记出现次数，`second` 记字符串，由于我这里没有写 `set` 的排序函数，所以出现次数我存的是负权。

题目查询其实就是在 `Trie` 的某个节点上求第 $k$ 大，

但是一个 `set` 求第 $k$ 大的时间复杂度不是 $O(\log n)$，而是 $O(k)$，直接这样求第 $k$ 大你就会获得 [95pts](https://www.luogu.com.cn/record/222259974) 的优秀成绩 ，接下来考虑如何优化，

我们用 `next` 函数求第 $k$ 大通常是这么写的：

```cpp
auto it=next(s.begin(),k-1);
```

如果 $k$ 非常大是很容易卡掉的，

但是上面的代码是从前往后，我们还可以从后往前：

```cpp
auto it=next(s.end(),-s.size()+x-1);
```

接着我们可以直接分成两种情况：

1. $k\times2\le size$ 时，我们从前往后求；
2. $k\times2> size$ 时，我们从后往前求。

找到这一个字符串后，再把这个字符串的所有前缀更新，

然后你就可以快乐的 AC 了。

# 代码：

```cpp
#include<bits/stdc++.h>
#define il inline
#define re register
using namespace std;
const int N=5e5+5;
struct Trie_Tree
{
    int son[26];
    multiset<pair<int,string>>s;
}trie[N];
int cnt;
il void insert(re string s)
{
    re int now=0;
    for(re char c:s)
	{
        re int j=c-'a';
        if(!trie[now].son[j])trie[now].son[j]=++cnt;
        now=trie[now].son[j];
        trie[now].s.insert({0,s});
    }
}
il void find(string s,int x)
{
    int now=0;
    for(re char c:s)
	{
        re int j=c-'a';
        if(!trie[now].son[j])
		{
            cout<<"404Error\n";
            return;
        }
        now=trie[now].son[j];
    }
    x=min(x,(int)trie[now].s.size());
    re auto it=trie[now].s.begin();
    if(x+x<=trie[now].s.size())it=next(trie[now].s.begin(),x-1);
    else it=next(trie[now].s.end(),-trie[now].s.size()+x-1);
    pair<int,string>res=*it;
    int val=res.first;
    string word=res.second;
    cout<<word<<'\n';
    now=0;
    for(re char c:word)
	{
        re int j=c-'a';
        now=trie[now].son[j];
        re auto it_node=trie[now].s.find({val,word});
        trie[now].s.erase(it_node);
        trie[now].s.insert({val-1,word});
    }
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0); 
    re int n,Q;
    cin>>n;
    for(re int i=0;i<n;i++)
	{
        string s;
        cin>>s;
        insert(s);
    }
    cin>>Q;
    while(Q--)
	{
        string s;
        int x;
        cin>>s>>x;
        find(s,x);
    }
    return 0;
}
```
