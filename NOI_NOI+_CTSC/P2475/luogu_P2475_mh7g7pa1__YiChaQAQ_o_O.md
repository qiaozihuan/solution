# 思路环节

因为这颗树是二叉树，所以我们可以依次确定对于每个点的左儿子节点，此节点，右儿子节点插入的顺序，我们发现，无论怎么处理上面的节点和左儿子，右儿子的关系，都不会影响到遍历到此子树的节点。

如图，图当该节点没有儿子节点的时候，就可以直接确定他的位置。

![](https://cdn.luogu.com.cn/upload/image_hosting/66fh42tk.png)

当这个点只有他自己和左儿子的时候：

这是两个点的情况，我们先记录点零，再记录点一，这种方法是可行的。

![](https://cdn.luogu.com.cn/upload/image_hosting/kdtzfjby.png)

而当两个点以上的情况时候，我们就只能先记录以左儿子为根的树，答案为 $1 \to 3 \to 2 \to 0$。

![](https://cdn.luogu.com.cn/upload/image_hosting/lmxrk6wd.png)

可以证明，如果在记录完左儿子为根的树上的节点之前插入该节点，会使答案不正确，即该节点拥有右子树，如图，还是刚才的 $4$ 个节点，但是当路径为 $1 \to 3 \to 0 \to 2$ 就是另外一种情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/072a5oob.png)

而当该节点拥有左儿子和右儿子的时候：

当左儿子为根的子树拥有的点等于右儿子为根的子树拥有的点时，因为加入根节点后每一次必然会换一次子树，所以要录入一次右子树的节点后接着录入左子树的节点，依次循环直到录入完，如图，这棵树的录入顺序为 $0 \to 3 \to 1 \to 2 \to 4$。

![](https://cdn.luogu.com.cn/upload/image_hosting/m8vwyk5h.png)

当左儿子为根的子树拥有的点小于右儿子为根的子树拥有的点时，就得先录入左儿子为根上子树的节点直到左儿子剩下没录入的节点比右儿子的节点数小一，接着录入根节点后依次录入左子树的节点后右子树的节点，循环直到录入完，如图，这棵树的录入顺序为 $1 \to 2 \to 0 \to 3 \to 5 \to 4$。

![](https://cdn.luogu.com.cn/upload/image_hosting/2shifxbi.png)

当以左儿子为根的子树的节点数大于右儿子所拥有的节点数时，就得先录入左儿子为根上子树的节点直到左儿子剩下没录入的节点和右儿子的节点数一样，随后就进行左儿子为根的子树的节点数等于右儿子为根的节点数的操作，如图，这棵树的录入顺序为 $1 \to 0 \to 3 \to 2 \to 4 \to 5$。

![](https://cdn.luogu.com.cn/upload/image_hosting/tvgiolhd.png)

# 代码展示

```cpp
#include<vector>
#include<iostream>
using namespace std;
int ls[91],rs[91],s[91],l[91],ans[91];//这5个数组分别为该节点的左儿子，右儿子，儿子个数，以该节点为根中录入顺序最靠左的节点，最后的答案。
vector<int >lft[91];//以当前节点为根的子树上所有录入的位置
int n;
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for (int i=0;i<=n;i++)	ls[i]=rs[i]=-1,lft[0].push_back(i);//初始化
	for (int i=1;i<=n;i++){
		int x;
		cin>>x;
		if (x>=100)	rs[x-100]=i;
		else ls[x]=i;
	}
	for (int i=n;i>=0;i--)
		s[i]=((ls[i]==-1)?0:(s[ls[i]]))+((rs[i]==-1)?0:(s[rs[i]]))+1;//计算出以点i为根节点的子树所有的节点个数
	for (int i=0;i<=n;i++){
		if (s[i]==1){
			ans[lft[i].back()]=i;
			continue;
		}//只有一个点
		if (rs[i]==-1){//只有左儿子
			if (s[i]>2){
				ans[lft[i][s[i]-1]]=i;
				for (int j=0;j<s[i]-1;j++)	lft[ls[i]].push_back(lft[i][j]);
			}//该子树上有多于两个节点
			else{
				ans[lft[i][0]]=i;
				lft[ls[i]].push_back(lft[i][1]);
			}//该子树上只有两个节点
			continue;
		}
		if (s[ls[i]]>s[rs[i]]){
			if (s[ls[i]]==s[rs[i]]+1){
				ans[lft[i][0]]=i;
				for (int j=1;j<s[i];j+=2)	lft[ls[i]].push_back(lft[i][j]);
				for (int j=2;j<s[i];j+=2)	lft[rs[i]].push_back(lft[i][j]);
				continue;
			}
			int jj=0;
			for (;jj<s[ls[i]]-s[rs[i]];jj++)	lft[ls[i]].push_back(lft[i][jj]);
			ans[lft[i][jj]]=i;
			for (int j=jj+1;j<s[i];j+=2)	lft[rs[i]].push_back(lft[i][j]);
			for (int j=jj+2;j<s[i];j+=2)	lft[ls[i]].push_back(lft[i][j]);
		}//以左儿子为根的子树上的节点个数大于以右儿子为根的子树上的节点个数
		if (s[rs[i]]>s[ls[i]]){
			int jj=0;
			for (;jj<s[rs[i]]-s[ls[i]]+1;jj++)	lft[rs[i]].push_back(lft[i][jj]);
			ans[lft[i][jj]]=i;
			for (int j=jj+1;j<s[i];j+=2)	lft[ls[i]].push_back(lft[i][j]);
			for (int j=jj+2;j<s[i];j+=2)	lft[rs[i]].push_back(lft[i][j]);
		}//以左儿子为根的子树上的节点个数小于以右儿子为根的子树上的节点个数
		if (s[ls[i]]==s[rs[i]]){
			ans[lft[i][0]]=i;
			for (int j=1;j<s[i];j+=2)	lft[rs[i]].push_back(lft[i][j]);
			for (int j=2;j<s[i];j+=2)	lft[ls[i]].push_back(lft[i][j]);
		}//以左儿子为根的子树上的节点个数等于以右儿子为根的子树上的节点个数
	}
	for (int i=0;i<=n;i++)	cout<<ans[i]<<" ";
}
```
