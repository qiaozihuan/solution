好难……

首先我们考虑暴力构造答案。

那么贪心的考虑，我们肯定会优先用 $9$，然后依次减小。

两个数字 $A,B$ 的先后顺序取决于两者字符串化后 $A'+B'$ 和 $B'+A'$ 的大小比较结果。

所以我们就有了一个简单的思路，枚举 $l\sim r$，把每个数变成字符串储存，然后排个序，组合起来，输出对应位置。

显然过不了，考虑优化。

如果我们按照优先级把每个数依次插入到 trie 中，我们会发现结尾在同一棵子树内的数字一定在目标字符串中是相邻位置。

这个是不难证明的。

因此这就启发我们这样考虑：

枚举 trie 树，按照 $9\sim 0$ 的顺序，依次考虑当前树中所有元素拼出的字符串长度总和，对于当前查询的 $k$ 的相对大小。

- 如果 $>k$，我们让 $k$ 减去对应长度和，然后去下一棵子树。

- 如果 $\le k$，就可以在这个子树里面继续寻找，直到处理到第 $18$ 位。

最后我们沿着 trie 树的这条链收集字符串，会获得若干个字符串，例如可能是 $1234,12341234$ 这个样子。

这时候我们需要把这些字符串按照最开始说的那个规则排序，要不然如果按照长度考虑会出问题，反例就是一个 $12345$，另一个是 $12345\dots 345123$，在第 $19$ 位两者不同。

因此我们必须按照最初的贪心规则进行重新排序，然后得到答案。

对于每个 $k$ 都要去 trie 上跑一次，还是很快的，$q$ 乘上若干个 $10$ 和 $18$，大概分析一下就差不多了。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

int p[20];
int a[20];
int b[20];
int vis[20];
int w[20];
inline char solve(int k) {
	string res="";
    int m=0;
    int pre=0;
    
    for (int i=1;i<=18;i++){
    	vis[i]=1;
	}
    w[0]=0;

    while (m<18){
        for (int i=9;i>=(m==0?1:0);i--){
            int len=m+1;
            int np=pre*10+i;
            int val=0;

            for (int j=1;j<=18;j++){
                if (a[j]>b[j]){
                	continue;
				}

                if (len<=j){
                    int l=max(a[j],np*p[j-len]);
                    int r=min(b[j],np*p[j-len]+p[j-len]-1);
                    if (l<=r){
                        val+=j*(r-l+1);
                    }
                }
				else{
                    int flag;
                    if (j<=m){
                        flag=vis[j] && (i==(res[m%j]-'0'));
                    }
					else{
                        flag=0;
                    }
                    if (flag){
                        if (a[j]<=w[j] && w[j]<=b[j]){
                            val+=j;
                        }
                    }
                }
            }

            if (k<val){
                for (int j=1;j<=m;j++){
                    if (vis[j]){
                        if (i!=(res[m%j]-'0')){
                        	vis[j]=0;
						}
                    }
                }
                res+=(char)('0'+i);
                pre=np;
                m=len;
                w[m]=pre;
                break;
            }
			else{
                k-=val;
            }
        }
    }
    vector<int> vec;
    vec.clear();
    for (int i=1;i<=18;i++){
        if (a[i]>b[i]){
        	continue;
		}
        if (vis[i]){
            if (a[i]<=w[i] && w[i]<=b[i]){
                vec.push_back(w[i]);
            }
        }
    }
	sort(vec.begin(), vec.end(), [](int x, int y){
	    string sx = to_string(x);
	    string sy = to_string(y);
	    return sx + sy > sy + sx;
	});
    for (int i=0;i<vec.size();i++){
    	int x=vec[i];
    	string ss=to_string(x);
    	int len=ss.size();
    	if (k<len){
    		return ss[k];
		}
		else{
			k-=len;
		}
	}
}
int q;
string ans;
int l,r;
signed main(){
	cin>>l>>r;
    p[0]=1;
    for (int i=1;i<=18;i++){
    	p[i]=p[i-1]*10;
	}
    for (int i=1;i<=18;i++){
        a[i]=max(l,p[i-1]);
        b[i]=min(r,p[i]-1);
    }
	cin>>q;
	while (q--){
		int x;
		cin>>x;
		ans+=solve(x); 
	}
	cout<<ans;
    return 0;
}
```
