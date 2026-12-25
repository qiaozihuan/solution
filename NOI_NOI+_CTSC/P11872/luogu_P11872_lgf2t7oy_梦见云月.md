### 思路：
01trie 模板题。

全局加一和查询就不赘述了，主要来考虑操作零。

这就是撤销和插入操作，但删除操作必须得到具体数值，所以我们思考过程如下：

我们设 $t$ 表示当前进行的全局加一的次数，$v_i$ 表示第 $i$ 个元素上次被修改时全局加一的次数，则得到 $A_x$ 增加了 $t-v_i$。

我们发现这极易维护，于是此题就做完了

### 代码:

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int inf=0x3f3f3f3f;
const int mod=1e9+7;
const int seed=233;
const int N=2e5+10;

struct Trie{
    int ch[N*32][2],w[N*32],rt,tot,maxh;
	int val[N*32];
    #define ls ch[u][0]
    #define rs ch[u][1]
    Trie(){
        rt=tot=0,maxh=31;
    }
    int mknode(){
        ++tot;
        ch[tot][0]=ch[tot][1]=w[tot]=val[tot]=0;
        return tot;
    }
    void mallain(int u){
        val[u]=0,w[u]=w[ls]+w[rs];
        if(rs){
        	val[u]^=(val[rs]<<1)|(w[rs]&1);
		}
        if(ls){
        	val[u]^=val[ls]<<1;
		}
    }
    void insert(int &u,int x,int dep){
        if(!u){
        	u=mknode();
		}
        if(dep==maxh){
        	w[u]++;
        	return;
		}
        insert(ch[u][x&1],x>>1,dep+1);
        mallain(u);
    }
    void erase(int &u,int x,int dep){
        if(dep==maxh){
        	w[u]--;
        	return;
		}
        erase(ch[u][x&1],x>>1,dep+1);
        mallain(u);
    }
    void add(int u){
        if(rs) add(rs);
        swap(ls,rs);
        mallain(u);
    }
}trie;
int n,m;
int v[1000005];
int ct;
int A[1000005];


signed main(){
	cin>>n>>m; 
	for (int i=1;i<=n;i++){
		int x;
		cin>>x;
		A[i]=x;
		trie.insert(trie.rt,x,1);
	}
    while(m--){
        int op;
        cin>>op;
		if(op==0){
            int x,y;
            cin>>x>>y;
        	trie.insert(trie.rt,y,1);
            trie.erase(trie.rt,A[x]+(ct-v[x]),1);
		
        	v[x]=ct;
        	A[x]=y;
		}
		else if(op==1){
			ct++;
			trie.add(trie.rt);
        }
        else{
        	cout<<trie.val[1]<<'\n';
		}
    }
    return 0;
}
```
