更新于 2025/1/25：修复了一处笔误。

注：本做法由 [RDFZchenyy](https://www.luogu.com.cn/user/567610) 提出，我实现，并在比赛最后五分钟 AC。

先说结论：若对于每一个满足 $st_{x_1,y_1,z_1}\le st_{x_2,y_2,z_2}(1\le x_1\le x_2\le a, 1\le y_1\le y_2\le b, 1\le z_1\le z_2\le c)$ 且 $st_{x,y,z}$ 的值为 $0$ 或 $1$ 的 $st$ 数组都有 $\sum_{i=1}^{x}\sum_{j=1}^{y}\sum_{k=1}^{z}st_{i,j,k}(a_{i,j,k}-b_{i,j,k})\ge0$，则能够达成目标，否则不能达成目标。

证明：我们可以把每一枚棋子看成一个点，若某一个棋子可以到达最终状态的某一个位置，就在这两个位置之间连一条边。则本题等价于判断这个二分图是否有完美匹配。然后可以发现前面的式子与霍尔定理等价，由此得证。

然后，我们注意到 $B,C\le6$。因此，我们可以暴力搜索出 $st$ 数组在 $y$ 和 $z$ 两维上所有可能的情况。根据插板法，最多只有 $C_{7+6-1}^{7-1}=924$ 种合法的情况。

对于第一维，我们考虑动态规划。直接枚举上一个状态是 $924^{924}$ 的，显然不可接受。考虑前缀和优化，规定每个 $st$ 数组的合法状态只能从他自己和把这个 $st$ 数组的某一个 $0$ 变成 $1$ 形成的合法状态转移过来，细节看代码。这样，时间复杂度就是 $O(AB\cdot C_{B+C}^{B})$ 的，可以通过本题。

代码：

```cpp
#include <iostream>
#include <map>
using namespace std;
#define int long long
int aa,bb,cc,a[10005][10][10],num[10],nxt[2005][10],tot,dp[10005][2005];//nxt 数组表示对于每个合法状态只将一个 0 变成 1 后形成的合法状态编号
bool ans;
struct node{
	int a[10];
	node(){
	}
	node(int a1,int a2,int a3,int a4,int a5,int a6){
		a[1]=a1;
		a[2]=a2;
		a[3]=a3;
		a[4]=a4;
		a[5]=a5;
		a[6]=a6;
	}
	/*bool operator<(const node rhs)const{
		if(a[1]!=rhs.a[1]){
			return a[1]<rhs.a[1];
		}
		if(a[2]!=rhs.a[2]){
			return a[2]<rhs.a[2];
		}
		if(a[3]!=rhs.a[3]){
			return a[3]<rhs.a[3];
		}
		if(a[4]!=rhs.a[4]){
			return a[4]<rhs.a[4];
		}
		if(a[5]!=rhs.a[5]){
			return a[5]<rhs.a[5];
		}
		return a[6]<rhs.a[6];
	}*/
}st[2005];

int ma[1000005];
// map<node,int> ma;
//一开始用的 map 被卡了
int to(node x){
	return ((((((((((x.a[1]<<3)|x.a[2])<<3)|x.a[3])<<3)|x.a[4])<<3)|x.a[5])<<3)|x.a[6]);
}

void dfs(int x){//暴搜出所有合法状态及 nxt
	if(x>bb){
		st[++tot]=node(num[1],num[2],num[3],num[4],num[5],num[6]);
		ma[to(st[tot])]=tot;
		for(int i=1;i<=bb;i++){
			if(num[i]!=num[i-1]){
				num[i]++;
				nxt[tot][i]=ma[to(node(num[1],num[2],num[3],num[4],num[5],num[6]))];
				num[i]--;
			}
			else{
				nxt[tot][i]=0;
			}
		}
		return;
	}
	for(int i=num[x-1];~i;i--){
		num[x]=i;
		dfs(x+1);
	}
	return;
}
void dfs2(int x){
	if(x>bb){
		ma[to(st[tot])]=0;
		return;
	}
	for(int i=num[x-1];~i;i--){
		num[x]=i;
		dfs(x+1);
	}
	return;
}
int read(void){
    int x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x*=10;
        x+=ch-'0';
        ch=getchar();
    }
    return x;
}
signed main(){
    int t;
    t=read();
    while(t--){
    	tot=0;
        ans=true;
        aa=read();
        bb=read();
        cc=read();
        num[0]=cc;
        num[1]=0;
        num[2]=0;
        num[3]=0;
        num[4]=0;
        num[5]=0;
        num[6]=0;
        dfs(1);
        for(int i=1;i<=aa;i++){
            for(int j=1;j<=bb;j++){
                for(int k=1;k<=cc;k++){
                    a[i][j][k]=read();
                }
            }
        }
        for(int i=1;i<=aa;i++){
            for(int j=1;j<=bb;j++){
                for(int k=1;k<=cc;k++){
                    a[i][j][k]-=read();
                }
            }
        }
        for(int i=1;i<=aa;i++){
        	for(int j=1;j<=tot;j++){
        		dp[i][j]=dp[i-1][j];//从自己转移
			}
			for(int j=1;j<=tot;j++){
        		for(int k=1;k<=bb;k++){
        			if(nxt[j][k]){
        				dp[i][j]=min(dp[i][j],dp[i][nxt[j][k]]);//从将一个 0 变成 1 后形成的合法状态转移
					}
				}
			}
			for(int j=1;j<=tot;j++){
				for(int k=1;k<=bb;k++){
					for(int l=1;l<=st[j].a[k];l++){
						dp[i][j]+=a[i][k][l];//加上这种状态本身的答案
					}
				}
				if(dp[i][j]<0){
					ans=false;
				}
			}
        }
        if(ans){
            putchar('T');
            putchar('A');
            putchar('K');
            putchar('\n');
        }
        else{
            putchar('N');
            putchar('I');
            putchar('E');
            putchar('\n');
        }
        dfs2(1);
    }
    return 0;
}
```
