鉴定为依托达芬。赛时没看懂题意结果挂飞。

我们先考虑一下如何化简操作串。

显然如果连续多次操作类型相同，如 `LLLLLLL` 之类，那么就相当于只做一次 `L`。

然后我们又发现如果某个子串只有 `L`,`R`，那么移来移去每一行内的东西是不变的只是所在的列会平移到最左或最右，于是只取决于最后一次操作。故对于 `LRRRLRL` 之类我们就可以只保留最后的 `L`。对只有 `U`,`D` 操作的子串同理。

然后我们又考虑对于任意相连的 `AB` 操作，如果 `A` 属于 `LR` 类，`B` 属于 `UD` 类，或者反之，那么两次操作之后所有字母一定挤在一个角落里。然后如果此时又来一个 `A` 操作，由于挤在角落里动不了所以又可以把这样的 `ABA` 压缩成 `AB`。

我们用栈模拟这个过程：

- 遍历 $s_1$ 到 $s_q$，对任意 $s_i$ 考虑。
- 若栈非空，且栈顶和 $s_i$ 都属于 `LR` 类或者 `UD` 类，那么弹掉栈顶。
- 若栈有至少两个元素，且与 $s_i$ 构成 `ABA`，则跳过。
- 否则加入 $s_i$。


最后栈中剩下的就是压缩后的操作串 $t$，我们发现一定是 `LURD` 或 `LDRU` 之类交替的形式，满足 $t_i$ 和 $t_{i+2}$ 不同为 `LR` 类或 `UD` 类，且 $t_i$ 和 $t_{i+1}$ 不同。然后循环节刚好是 4。

于是我们分析每一个循环节后有什么变化。我们先处理前 **至少两次** 操作把所有字母挤到某个角落之后，剩下的操作串形成总长度为 4 的倍数的若干循环节。经过一番手玩之后发现由于所有字母已经挤在了某个角落，每次循环之后所有字母占据的位置还是不变的，也就是如果上一次循环之后 $(r,c)$ 有字母，那么这一次循环之后 $(r,c)$ 也有字母，但是与上一次的内容就天差地别了。可能上一次 $(r_i,c_i)$ 位置上的字母在一次循环之后到达了 $(r_j,c_j)$。而这样的 $(r_i,c_i)\to (r_j,c_j)$ 的关系是恒定的。于是我们倍增处理一下某个位置上的字母在操作 $2^i$ 次后到了哪里就可以了。

然后写一下你发现这是依托，调教 Deepseek 若干年后得到了以下 AC 代码，正好 4.99k：

```cpp
#include<bits/stdc++.h>
using namespace std;
int t,n,m,q;
string ch[1000005],fp,op;
char tmp[1000005];
pair<int,int>tid[1000005];
vector<vector<pair<int,int>>>to[20],ans;
int tcnt;
void work(int l,int r){
    for(int x=l;x<=r;x++){
		if(op[x]=='L'){
			for(int i=1;i<=n;i++){
			    tcnt=0;
			    for(int j=1;j<=m;j++){
				   	if(ch[i][j]!='.')tmp[++tcnt]=ch[i][j];
				}
			    for(int j=1;j<=tcnt;j++)ch[i][j]=tmp[j];
				for(int j=tcnt+1;j<=m;j++)ch[i][j]='.';
			}
		}else if(op[x]=='R'){
			for(int i=1;i<=n;i++){
				tcnt=0;
				for(int j=1;j<=m;j++){
					if(ch[i][j]!='.')tmp[++tcnt]=ch[i][j];
				}
				for(int j=m-tcnt+1;j<=m;j++)ch[i][j]=tmp[j-(m-tcnt)];
				for(int j=1;j<=m-tcnt;j++)ch[i][j]='.';
            }
		}else if(op[x]=='U'){
			for(int j=1;j<=m;j++){
				tcnt=0;
				for(int i=1;i<=n;i++){
					if(ch[i][j]!='.')tmp[++tcnt]=ch[i][j];
				}
				for(int i=1;i<=tcnt;i++)ch[i][j]=tmp[i];
				for(int i=tcnt+1;i<=n;i++)ch[i][j]='.';
			}
		}else{
		    for(int j=1;j<=m;j++){
				tcnt=0;
				for(int i=1;i<=n;i++){
					if(ch[i][j]!='.')tmp[++tcnt]=ch[i][j];
				}
				for(int i=n-tcnt+1;i<=n;i++)ch[i][j]=tmp[i-(n-tcnt)];
				for(int i=1;i<=n-tcnt;i++)ch[i][j]='.';
			}
		}
	}
}
int main(){
	//freopen("twenty26.in","r",stdin);
	//freopen("twenty26.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
	cin>>t;
	while(t--){
		cin>>n>>m;
        ans.resize(n+1);
		for(int i=1;i<=n;i++){
			cin>>ch[i];
			ch[i]=' '+ch[i];
		}
        for(int i=0;i<=n;i++)ans[i].resize(m+1);
        for(int k=0;k<20;k++){
            to[k].resize(n+1);
            for(int i=0;i<=n;i++)to[k][i].resize(m+1);
        }
        op.clear();
		cin>>fp;
		q=fp.size();
		fp=' '+fp;
        for(int i=1;i<=q;i++){
            if(op.empty())op.push_back(fp[i]);
            else{
                int nl=op.size();
                while(!op.empty()&&((op[nl-1]=='L'||op[nl-1]=='R')^(fp[i]=='U'||fp[i]=='D'))){
                    op.pop_back();
                    nl=op.size();
                }
                if(op.size()>=2&&op[nl-2]==fp[i])continue;
                else op.push_back(fp[i]);
            }
        }
        q=op.size();
        op=' '+op;
        if(q<6){
            work(1,q);
            for(int i=1;i<=n;i++){
			    for(int j=1;j<=m;j++)cout<<ch[i][j];
			    cout<<endl;
		    }
        }else{
            int ex=(q-(q-2)/4*4);
            work(1,ex);
            q-=ex;
            for(int i=1;i<=n;i++){
                for(int j=1;j<=m;j++){
                    if(ch[i][j]!='.')to[0][i][j]=ans[i][j]=make_pair(i,j);
                    else to[0][i][j]=ans[i][j]=make_pair(0,0);
                }
            }
            for(int x=ex+1;x<=ex+4;x++){
		        if(op[x]=='L'){
			        for(int i=1;i<=n;i++){
			            tcnt=0;
			            for(int j=1;j<=m;j++){
				   	        if(to[0][i][j]!=make_pair(0,0))tid[++tcnt]=to[0][i][j];
				        }
			            for(int j=1;j<=tcnt;j++)to[0][i][j]=tid[j];
				        for(int j=tcnt+1;j<=m;j++)to[0][i][j]=make_pair(0,0);
			        }
		        }else if(op[x]=='R'){
			        for(int i=1;i<=n;i++){
				        tcnt=0;
				        for(int j=1;j<=m;j++){
					        if(to[0][i][j]!=make_pair(0,0))tid[++tcnt]=to[0][i][j];
				        }
				        for(int j=m-tcnt+1;j<=m;j++)to[0][i][j]=tid[j-(m-tcnt)];
				        for(int j=1;j<=m-tcnt;j++)to[0][i][j]=make_pair(0,0);
                    }
		        }else if(op[x]=='U'){
			        for(int j=1;j<=m;j++){
				        tcnt=0;
				        for(int i=1;i<=n;i++){
					        if(to[0][i][j]!=make_pair(0,0))tid[++tcnt]=to[0][i][j];
				        }
				        for(int i=1;i<=tcnt;i++)to[0][i][j]=tid[i];
				        for(int i=tcnt+1;i<=n;i++)to[0][i][j]=make_pair(0,0);
			        }
		        }else{
		            for(int j=1;j<=m;j++){
				        tcnt=0;
				        for(int i=1;i<=n;i++){
					        if(to[0][i][j]!=make_pair(0,0))tid[++tcnt]=to[0][i][j];
				        }
				        for(int i=n-tcnt+1;i<=n;i++)to[0][i][j]=tid[i-(n-tcnt)];
				        for(int i=1;i<=n-tcnt;i++)to[0][i][j]=make_pair(0,0);
			        }
		        }
	        }
            for(int k=1;k<20;k++){
                for(int i=1;i<=n;i++){
                    for(int j=1;j<=m;j++){
                        pair<int,int>res=to[k-1][i][j];
                        to[k][i][j]=to[k-1][res.first][res.second];
                    }
                }
            }
            int cnt=q/4;
            for(int k=19;k>=0;k--){
                if(cnt&(1<<k)){
                    for(int i=1;i<=n;i++){
                        for(int j=1;j<=m;j++){
                            pair<int,int>res=ans[i][j];
                            ans[i][j]=to[k][res.first][res.second];
                        }
                    }
                }
            }
            for(int i=1;i<=n;i++){
                for(int j=1;j<=m;j++){
                    pair<int,int>res=ans[i][j];
                    if(res==make_pair(0,0))cout<<'.';
                    else cout<<ch[res.first][res.second];
                }
                cout<<endl;
            }
        }
	}
}
```
