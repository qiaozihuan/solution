**贡献一发 Splay 题解。**

-------------

## 1.分析

首先发现这里建的边并不好反映的平衡树上，于是想到将所有的边也化成点。

### 对于加边操作：

判断两个点是否不在一棵 Splay 上，同时满足这两个点应是两条链的两端，即将两个点分别旋转到根后，其左子树和右子树只能有一个。

加边时我们默认新加的边的左儿子为 $x$，右儿子为 $y$，则需要保证 $x$ 的右子树为空。不为空则要把 $x$ 的子树翻转。对于 $y$ 的处理则相反。

### 对于删边操作：

判断两个点是否由一条边直接相连，即这两个点之间有且仅有一个点。处理方法：将 $x$ 旋转到根，再将 $y$ 旋转为 $x$ 的儿子，如果 $y$ 的某一个孩子的子树大小为 $1$，则进行删边的操作即可。

### 对于修改操作：

同样判断两个点是否由一条边直接相连，处理方法同删边操作。最后将删除变为修改这条边对应点的权值即可。

### 对于检查操作：

直接判断两个点是否在一颗 Splay 上即可。

### 对于查询操作：

先进行一次检查。接着使 $x$ 到根，$y$ 转到 $x$ 的儿子。如果 $y$ 是 $x$ 的左儿子，就意味着 $y$ 在 $x$ 左边，那么就一直找左儿子，得到的就是最左边的节点。所需的时间就是 $y$ 子树的权值之和。

## 2.细节：

### 检查部分：

先将 $y$ 转到根，再将 $x$ 转到根。如果二者在一颗 Splay 上，那么 $y$ 的根一定是 $x$，暴力往上找祖先即可，时间复杂度由 Splay 保证。如果不在一颗 Splay 上，也顺便做到将两个点分别转到根的操作，保证了时间复杂度。

### 删边部分：

注意删边要同时断掉两条边。由于 $x$ 在根位置，即断掉 $x$ 与 $y$ 的边和 $y$ 与其某个孩子的边。

由于这个孩子的子树大小为 $1$，并且删掉后不会复用（每次新加点，如果你比较节省的话另当别论），因此只需将 $y$ 的对应孩子指针改为 $0$，而 $y$ 与 $x$ 的边删掉后 $y$ 还需要使用，**因此要将 $y$ 的父亲指针改为 $0$**，否则你就会~~像我一样~~卡在 $50$ 分。

### 空间问题：

首先每个点要开一个，加入每条边也要开一个，总共要开 $\mathcal O(n+q)$，即 $3\times 10^5$ 的数组！否则你就会~~像我一样~~卡在 $20$ 或 $60$ 分。

## 3.代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,int> p;
int n,m,idx;
struct Splay{
    int a[300005],ch[300005][2],cnt[300005],fa[300005],sz[300005],sum[300005];
	bool rev[300005];
	int newnode(int k,int c){//k为权值，c为节点的数的个数
		idx++;
		ch[idx][0]=ch[idx][1]=0;
		cnt[idx]=sz[idx]=c,sum[idx]=a[idx]=k;
		return idx;
	}
	void operate(int x){//进行翻转
		swap(ch[x][0],ch[x][1]);
	}
	void push_up(int x){
		sz[x]=sz[ch[x][0]]+sz[ch[x][1]]+cnt[x];
		sum[x]=sum[ch[x][0]]+sum[ch[x][1]]+a[x];
	}
	void push_down(int x){
		if(!rev[x]) return;
		if(ch[x][0]){
			operate(ch[x][0]);
			rev[ch[x][0]]^=1;//注意是^1
		}
		if(ch[x][1]){
			operate(ch[x][1]);
			rev[ch[x][1]]^=1;
		}
		rev[x]=0;//注意标记清空
	}
	int getrt(int x){
		if(fa[x]) return getrt(fa[x]);//直接暴力跳fa
		return x;
	}
    int get(int x){
        return ch[fa[x]][1]==x;
    }
    void rotate(int x){
        int y=fa[x];
        int z=fa[y];
        int tp=get(x),tp2=get(y);
		push_down(y),push_down(x);//记得push_down
        ch[y][tp]=ch[x][tp^1];
        fa[ch[x][tp^1]]=y;
        ch[x][tp^1]=y;
        fa[y]=x;
        fa[x]=z;
        if(z) ch[z][tp2]=x;
        push_up(y);
        push_up(x);
    }
    void splay(int x,int tar){
		if(!x) return;
        for(int fth;(fth=fa[x])!=tar;rotate(x)){
            if(fa[fth]!=tar){
                if(get(x)==get(fth)) rotate(fth);
                else rotate(x);
            }
        }
    }
	bool insert(int x,int y,int z){
		splay(y,0);
		push_down(y);
		splay(x,0);
		push_down(x);
		if((ch[x][0]&&ch[x][1])||(ch[y][0]&&ch[y][1])||(getrt(y)==x)) return 0;
		if(ch[x][1]){
			operate(x);
			rev[x]=1;
		}
		if(ch[y][0]){
			operate(y);
			rev[y]=1;
		}
		int xx=newnode(z,1);
		ch[xx][0]=x,ch[xx][1]=y;
		fa[x]=fa[y]=xx;
		push_up(xx);
		return 1;
	}
	bool erase(int x,int y){
		splay(y,0);
		push_down(y);
		splay(x,0);
		push_down(x);
		if(getrt(y)!=x) return 0;
		splay(y,x);
		if(sz[ch[y][0]]==1){
			ch[y][0]=0;
			fa[y]=0;
			push_up(y);
			ch[x][1]=0;
			push_up(x);
		}
		else if(sz[ch[y][1]]==1){
			ch[y][1]=0;
			fa[y]=0;
			push_up(y);
			ch[x][0]=0;
			push_up(x);
		}
		else return 0;
		return 1;
	}
	bool modify(int x,int y,int z){
		splay(y,0);
		push_down(y);
		splay(x,0);
		push_down(x);
		if(getrt(y)!=x) return 0;
		splay(y,x);
		if(sz[ch[y][0]]==1){
			a[ch[y][0]]=sum[ch[y][0]]=z;
			push_up(y);
			push_up(x);
		}
		else if(sz[ch[y][1]]==1){
			a[ch[y][1]]=sum[ch[y][1]]=z;
			push_up(y);
			push_up(x);
		}
		else return 0;
		return 1;
	}
	bool check(int x,int y){
		splay(y,0);
		push_down(y);
		splay(x,0);
		push_down(x);
		return getrt(y)==x;
	}
	p query(int x,int y){
		splay(y,x);
		if(ch[x][0]==y){
			int ti=sum[y];
			push_down(y);//每次找孩子前要push_down
			while(ch[y][0]){
				y=ch[y][0];
				push_down(y);
			}
			return make_pair(y,ti);
		}
		else{
			int ti=sum[y];
			push_down(y);
			while(ch[y][1]){
				y=ch[y][1];
				push_down(y);
			}
			return make_pair(y,ti);
		}
	}
}BST;
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		BST.newnode(0,1);//真正的节点的权值都为0
	}
	while(m--){
		char op[10];
		scanf("%s",op);
		if(op[0]=='a'){
			int x,y,z;
			scanf("%d%d%d",&x,&y,&z);
			bool ok=BST.insert(x,y,z);
			printf("%s\n",ok? "OK":"ERROR");
		}
		else if(op[2]=='l'){
			int x,y;
			scanf("%d%d",&x,&y);
			bool ok=BST.erase(x,y);
			printf("%s\n",ok? "OK":"ERROR");
		}
		else if(op[0]=='c'){
			int x,y,z;
			scanf("%d%d%d",&x,&y,&z);
			bool ok=BST.modify(x,y,z);
			printf("%s\n",ok? "OK":"ERROR");
		}
		else if(op[0]=='r'){
			int x,y;
			scanf("%d%d",&x,&y);
			bool ok=BST.check(x,y);
			printf("%s\n",ok? "YES":"NO");
		}
		else{
			int x,y;
			scanf("%d%d",&x,&y);
			bool ok=BST.check(x,y);
			if(!ok){
				printf("ERROR\n");
				continue;
			}
			p ans=BST.query(x,y);
			printf("%d %d\n",ans.first,ans.second);
		}
	}
    return 0;
}
```
