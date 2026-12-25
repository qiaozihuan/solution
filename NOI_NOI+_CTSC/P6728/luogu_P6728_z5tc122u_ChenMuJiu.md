## 1. Description

我们称一个数列的子序列为：在数列中删除若干个数（可以不删除）且不改变剩下的数的顺序得到的序列。

称一个数列 $S$ 的字典序比 $T$ 小当且仅当满足以下两个条件之一：

1. 对于最小的满足 $S_i\ne T_i$ 的 $i$，满足 $S_i<T_i$。
2. $S$ 是 $T$ 的前缀。

称一个 $n$ 项数列 $S$ 的哈希值为：$(\sum_{i=1}^n S_i\times B^{n-i} )\bmod M$，其中 $B$ 和 $M$ 是给定常数。

现在给出一个数列 $a$，求 $a$ 字典序前 $k$ 小的子序列的哈希值。

## 2. Solution

这种求出字典序前 $k$ 小的序列的相关题目，我们一般都是利用 dfs 从小到大数出前 $k$ 小的序列的，这一题也不例外，所以考虑 dfs 求解。

我们首先考虑到字典序相同的序列一定要一起处理，否则对于样例二，就会出现这样的情况：

首先我们拿出了最小值 $1$，选择下标更小的那一个继续递归，得到两个序列：$1,1$ 和 $1,3$，但是显然，这两个序列的字典序都比取出下标更大的 $1$ 得到的序列字典序大，也就不满足从小到大数出前 $k$ 小的序列。

但是只记录递归到某一时刻，字典序相同的序列有多少个是绝对不够的，同样对于样例二，选择第一个 $1$ 可以拓展出 $1,1$ 和 $1,3$，而选择第二个 $1$ 就不可以如此拓展，所以实际上，我们需要在参数中使用 vector 记录当前字典序相同的序列末尾下标。

然后我们还要记录当前序列的哈希值，原因就是为了计算答案。

现在我们来考虑递归函数中如何求解，首先，由于当前记录的序列字典序都相同，因此在后面接上更小的值一定可以得到字典序更小的序列，所以我们从小到大枚举整个值域，假定在后面要接上 $x$，然后枚举当前序列可能的末尾下标 $y$，求出 $x$ 所有出现在 $y$ 之后的位置，这一步可以先记录 $x$ 所有出现的位置然后二分求出第一个出现在 $y$ 之后的位置，放入临时数组中，最后将这个临时数组作为序列的末尾向后递归即可。

但是暴力枚举铁超时，所以我们考虑略过一些不可能往后继续递归的 $x$，记录每一个值 $x$ 最后出现的位置 $p_x$，那么我们只需要遍历所有 $p_x$ 大于当前序列可能的末尾下标最小值的 $x$ 即可，这一步可以使用倍增跳过，那么最后的时间复杂度就是 $O(k\log n)$ 了。

## 3. Code

```c++
/*by qwer6*/
/*略去缺省源与快读快写*/
const int N=1e5+5;
int n,m,w,base,mod;
int a[N],st[20][N];
vector<int>place[N];
int add(int x,int y){
	x+=y;
	return x>=mod?x-mod:x;
}
int mul(int x,int y){
	long long res=1ll*x*y;
	return res>=mod?res%mod:res;
}
void dfs(vector<int> &tail,int hsh){
	for(int x=1;x<=w;x++){
		for(int j=17;j>=0;j--){
			if(x+(1<<j)>w)continue;
			if(st[j][x]<=tail[0])x+=1<<j;
		}
		if(st[0][x]<=tail[0])continue;
		vector<int>tmp;
		tmp.clear();
		int val=add(mul(hsh,base),x%mod);
		for(int pos:tail){
			int be=upper_bound(place[x].begin(),place[x].end(),pos)-place[x].begin();
			for(int i=be;i<place[x].size();i++){
				tmp.push_back(place[x][i]);
				write(val),Nxt;
				if(!m)exit(0);
			}
		}
		dfs(tmp,val);
	}
}
signed main(){
	read(n),read(m),read(base),read(mod);
	for(int i=1;i<=n;i++){
		read(a[i]);
		tomax(w,a[i]);
		place[a[i]].push_back(i);
	}
	for(int i=1;i<=w;i++)
		st[0][i]=place[i].empty()?0:place[i][place[i].size()-1];
	for(int j=1;j<=17;j++)
		for(int i=1;i+(1<<j)-1<=w;i++)
			st[j][i]=max(st[j-1][i],st[j-1][i+(1<<j-1)]); 
	vector<int>p;
	p.clear();
	p.push_back(0);
	int tmp=m;
	dfs(p,0);
	for(int i=tmp;i>=1;i--)write(ans[i]),Nxt;
}
```
