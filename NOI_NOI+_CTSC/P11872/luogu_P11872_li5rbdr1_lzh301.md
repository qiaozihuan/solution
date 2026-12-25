## P11872 题解

### 题意

需要实现单点修改，全局加一，和全局异或和查询。

### 思路
一眼 01-Trie 板子，具体介绍详见 [oiwiki-Trie](https://oi-wiki.org/string/trie/)。

这里进行一些补充说明。

#### 操作 0 

将一个点的权值修改，对应 Trie 上的操作为删除原有点并增加一个新的点，但是要注意的是原有点的权值并不是存储的数值，还有全局加一的部分。所以应该记下全局加一操作的次数 $t$，上一次改这个点时的全局加一次数 $v[i]$，则现在该点的值为数组存的值加 $t$ 减 $v[i]$。

#### 操作 1 

稍微解释一下全局加一操作。  
已知二进制数加一为从后找到第一个 $0$，将其改成 $1$，然后把后面的所有 $1$ 都变成 $0$。注意到 Trie 是从后往前存的，所以只需要把 $0$ 和 $1$ 全部交换，也就是左右子树交换，然后顺着新的 $0$ 也就是左子树继续往下递归就好了。

最后附上代码
```cpp
#include<bits/stdc++.h>
using  namespace std;
const int N=100010;
int n,q;
int a[N];
int v[N];
int s[N*20][2];
int w[N*20],xorv[N*20];
int maxh=21;
int cnt;
int add_node(){
	cnt++;
	s[cnt][0]=s[cnt][1]=w[cnt]=xorv[cnt]=0;
	return cnt;
}
void maintain(int o){
	w[o]=xorv[o]=0;
	if(s[o][0]){
		w[o]+=w[s[o][0]];
		xorv[o]^=(xorv[s[o][0]]<<1);
	}
	if(s[o][1]){
		w[o]+=w[s[o][1]];
		xorv[o]^=(xorv[s[o][1]]<<1)|(w[s[o][1]]&1);
	}
	w[o]=w[o]&1;
}
void insert(int &o,int x,int dep){
	if(!o)o=add_node();
	if(dep==maxh){w[o]++;return ;}
	insert(s[o][x&1],x>>1,dep+1);
	maintain(o);
}
void erase(int o,int x,int dep){
	if(dep==maxh){w[o]--;return ;}
	erase(s[o][x&1],x>>1,dep+1);
	maintain(o);
}
void addall(int o){
	swap(s[o][0],s[o][1]);
	if(s[o][0])addall(s[o][0]);
	maintain(o);
}
signed main(){
	cin>>n>>q;
	int root=0;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		insert(root,a[i],1);
	}
	int t=0;
	while(q--){
		int op,x,p;
		cin>>op;
		if(op==0){
			cin>>x>>p;
			erase(root,a[x]+t-v[x],1);
			insert(root,p,1);
			a[x]=p;
			v[x]=t;
		}else if(op==1){
			addall(root);
			t++;
		}else{
			cout<<xorv[root]<<endl;
		}
	}
}
```
