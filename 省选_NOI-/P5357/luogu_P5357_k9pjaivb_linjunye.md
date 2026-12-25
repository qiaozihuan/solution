#### 前言：

若想获得更好的阅读体验，请先做这两题：
- [P3808 AC 自动机（简单版）](https://www.luogu.com.cn/problem/P3808)
- [P3796 AC 自动机（简单版 II）](https://www.luogu.com.cn/problem/P3796)

如果你不懂 AC 自动机，可以阅读此博客：

[yyb 大佬的博客](https://www.cnblogs.com/cjyyb/p/7196308.html)

#### 第一次提交
初看题目，可以发现，与 AC 自动机（简单版 II）差不多。

这里不再赘述，直接看代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
struct tree{
	int fail,son[30],end;
}T[200010];
int cnt;
struct Ans{
	int tot;
}ans[200010];
void build(string s,int pos){//构造字典树 
	int len=s.size();
	int root=0;
	for(int i=0;i<len;i++){
		if(!T[root].son[s[i]-'a'])
			T[root].son[s[i]-'a']=++cnt;
		root=T[root].son[s[i]-'a'];
	}
	T[root].end=pos;//以这个字母为结尾的单词下标 
	return; 
}
void Fail(){//构造指针 
	queue<int>Q;
	for(int i=0;i<26;i++){
		if(T[0].son[i]){
			T[T[0].son[i]].fail=0;
			Q.push(T[0].son[i]);
		}
	}
	while(!Q.empty()){
		int d=Q.front();
		Q.pop();
		for(int i=0;i<26;i++){
			if(T[d].son[i]){
				T[T[d].son[i]].fail=T[T[d].fail].son[i];
				Q.push(T[d].son[i]);
			}
			else T[d].son[i]=T[T[d].fail].son[i];
		}
	}
	return;
}
void query(string s){
	int len=s.size();
	int root=0;
	for(int i=0;i<len;i++){
		root=T[root].son[s[i]-'a'];
		for(int j=root;j;j=T[j].fail)
			ans[T[j].end].tot++;
	}
	return;
}
int n;
string s[200010],text;
int main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>s[i];
		build(s[i],i);
	}
	T[0].fail=0;
	Fail();
	cin>>text;
	query(text);
	for(int i=1;i<=n;i++)
		cout<<ans[i].tot<<"\n";
	return 0;
}
```
然后——
![](https://cdn.luogu.com.cn/upload/image_hosting/9gfhwakm.png)
#### 第二次提交
上次提交不仅有 WA，还有 TLE。

于是我们重新阅读题干。

**数据不保证任意两个模式串不相同。**

原来如此，那么我们需要将 `T[root].end=pos;` 改为：
```cpp
	if(!T[root].end)T[root].end=pos;//此单词没出现，记录 
	Map[pos]=T[root].end;//Map[i]代表第i个模式串与的第T[root].end个模式串相同 
```
（补充：`T[root].end` 代表节点 root 所记录的字符为一个模式串的末尾。）

所以，我们的输出也要做一些小小的改动。
```cpp
printf("%d\n",ans[Map[i]]);//ans就是存答案的数组
```
但是，第二次提交也不能 AC。~~还 AC 自动机呢……~~
![](https://cdn.luogu.com.cn/upload/image_hosting/q97wgylp.png)
#### 第三次提交 拓扑排序优化
为什么 AC 自动机会 TLE？那是因为某些数据能将 AC 自动机的 $\Theta(n)$ 卡成 $\Theta(nm)$。

（说明：时间复杂度中的 $n$ 为 $\sum\limits_{i=1}^{n}t_{i}$，$m$ 为文本串 $S$ 的长度。）

我们可以通过建图来验证上面的说法。
![](https://cdn.luogu.com.cn/upload/image_hosting/ch8ebhgr.png)
如图，假设我们先访问节点三，则根据 Fail 指针，会依次跳到节点五、节点十。

再假设后面，我们访问到节点五，则根据 Fail 指针，会跳到节点十，节点十就重复访问了，我们的时间就浪费在这些地方。

这时，我们肯定可以想到一点：

我们可以将访问到的节点打上标记，最后再把节点“上传”，就可以实现一个十分稳定的 AC 自动机了。

想法的确不错，可是我们该怎么知道先从最下面开始呢？

欸，还真有，那就是使用拓扑排序！

我们把 Fail 指针看作一条边，则以这种方式造的图一定是 DAG（原理见下）。

那么，入度为零的点就是末尾了！

[附代码](https://www.luogu.com.cn/paste/wfynr6cu)。
#### “拓扑排序优化”的原理
这里讲述到 Fail 指针的工作目的。

我们先定义一个名词——Fail 链：由 Fail 指针构成的链。

接下来开始讲正事。

Fail 指针，顾名思义，就是匹配失败时，跳到其他节点，该节点与此节点有某些相似之处。

那么，一旦匹配不到这个字符，就会跳出，并且不会再次出现在这个 Fail 链中（不然你还是会不匹配），于是这个 Fail 链是 DAG。

也就是说，入度为零的点，必定是一个 Fail 链的末尾（否则将有其他节点指向它）。

那么，因为我们的“上传”是从末尾加起，将不会造成节点的重复，因此效率大大提高。

那么，打标记的时间复杂度为 $\Theta(m)$，拓扑排序的时间复杂度为 $\Theta(n)$，总的时间复杂度是 $\Theta(n+m)$。
