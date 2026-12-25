糖糖题。写的我身心不适。

考虑有一些明显的无解，边的奇偶性，同色边的奇偶性，是否成树，巴拉巴拉。

这些都是好处理的，问题就是怎么构造方案。

这是一个经典的东西，我们从叶子考虑，这是固定的，对于这个颜色，我们选择当前这个颜色出现次数最多的点，两点连边，然后更新。

什么道理呢？贪心的想，要是小的互相消耗，大的就无法消除了，所以我们优先用确定的小的消除大的。

怎么维护，可以用 $\texttt{set}$，剩下就是些模拟的东西了，思路相同就很好写了。


:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n;
int w[300005];
int b[300005];
int d[300005];
vector<pair<int,pair<int,int> > >ans;
void solve(){
	ans.clear();
	cin>>n;
	for (int i=1;i<=n;i++){
		cin>>w[i]>>b[i];
		d[i]=w[i]+b[i];
	}

    if (n==1){
        if (!d[1]){
        	cout<<"Yes\n";
		}
        else{
        	cout<<"No\n";
		}
        return;
    }

    int sum1=0;
	int sum2=0;
    for (int i=1;i<=n;i++){
        sum1+=d[i];
        sum2+=w[i];
    }
    int flag=1;
    if (sum1!=2*(n-1) || (sum2&1)){
    	flag=0;
	}
    for (int i=1;i<=n;i++){
        if (d[i]<=0 || d[i]>n-1){
        	flag=0;
		}
    }

    if (!flag){
        cout<<"No\n";
        return;
    }
	set<pair<int,pair<int,int> > >sw,sb;
    for (int i=1;i<=n;i++){
        if (w[i]>0){
        	sw.insert(make_pair(w[i],make_pair(d[i],i)));
		}
        if (b[i]>0){
        	sb.insert(make_pair(b[i],make_pair(d[i],i)));
		}
    }
	queue<int>q;
	for (int i=1;i<=n;i++){
		if (d[i]==1){
			q.push(i);
		}
	}

    int num=n;
    flag=0;

    while (ans.size()<n-1){
    	while (q.size() && d[q.front()]!=1){
    		q.pop();
		}
        if (!q.size()){
            flag=1;
            break;
        }
		int x=q.front();
		q.pop();
		int col;
        if (w[x]>0){
        	col=0;
		}
        else{
        	col=1;
		}

        if (num==2){
            int v=-1;
            for (int i=1;i<=n;i++){
                if (i!=x && d[i]>0){
                    v=i;
                    break;
                }
            }

            if (col==0){
                if (w[v]<=0){
                    flag=1;
                    break;
                }
            }
			else{
                if (b[v]<=0) {
                    flag=1;
                    break;
                }
            }
            if (col==0){
            	w[x]--;
            	d[x]--;
            	w[v]--;
            	d[v]--;
			}
			else{
				b[x]--;
				d[x]--;
				b[v]--;
				d[v]--;
			}
			num--;
            ans.push_back(make_pair(x,make_pair(v,col)));
            break;
        }

        int v=-1;

        if (col==0){
            if (!sw.size()){
                flag=1;
                break;
            }

            set<pair<int,pair<int,int> > >::iterator it=sw.end();
            it--;
            while (it!=sw.end()){
            	int tot=(*it).second.first;
            	int id=(*it).second.second;
                if (id!=x && tot>1){
                    v=id;
                    break;
                }
                if (it==sw.begin()){
                	break;
				}
                --it;
            }
        }
		else{
            if (!sb.size()){
                flag=1;
                break;
            }
	        set<pair<int,pair<int,int> > >::iterator it=sb.end();
			it--;    
            while (it!=sb.end()){
                int tot=(*it).second.first;
	            int id=(*it).second.second;
                if (id!=x && tot>1){
                    v=id;
                    break;
                }
                if (it==sb.begin()){
                	break;
				}
                --it;
            }
        }

        if (v==-1){
            flag=1;
            break;
        }

		
        int wv=w[v];
		int bv=b[v];
		int dv=d[v];

        if (col==0){
            sw.erase(make_pair(w[x],make_pair(d[x],x)));
            sw.erase(make_pair(w[v],make_pair(d[v],v)));
            if (b[x]>0){
            	sb.erase(make_pair(b[x],make_pair(d[x],x)));
			}
			if (b[v]>0){
				sb.erase(make_pair(b[v],make_pair(d[v],v)));
			}
            w[x]--;
            w[v]--;
            d[x]--;
            d[v]--;
            if (w[x]){
            	sw.insert(make_pair(w[x],make_pair(d[x],x)));
			}
			if (w[v]){
				sw.insert(make_pair(w[v],make_pair(d[v],v)));
			}
			if (b[x]>0){
            	sb.insert(make_pair(b[x],make_pair(d[x],x)));
			}
			if (b[v]>0){
				sb.insert(make_pair(b[v],make_pair(d[v],v)));
			}
        }
		else{
            sb.erase(make_pair(b[x],make_pair(d[x],x)));
            sb.erase(make_pair(b[v],make_pair(d[v],v)));
            if (w[x]>0){
            	sw.erase(make_pair(w[x],make_pair(d[x],x)));
			}
			if (w[v]>0){
				sw.erase(make_pair(w[v],make_pair(d[v],v)));
			}
        	b[x]--;
        	b[v]--;
        	d[x]--;
        	d[v]--;
        	if (b[x]){
            	sb.insert(make_pair(b[x],make_pair(d[x],x)));
			}
			if (b[v]){
				sb.insert(make_pair(b[v],make_pair(d[v],v)));
			}
			if (w[x]>0){
            	sw.insert(make_pair(w[x],make_pair(d[x],x)));
			}
			if (w[v]>0){
				sw.insert(make_pair(w[v],make_pair(d[v],v)));
			}
		}
		ans.push_back(make_pair(x,make_pair(v,col)));
        if (d[v]==1){
        	q.push(v);
		}
        num--;
    }

    if (flag || ans.size()!=n-1){
        cout<<"No\n";
        return;
    }

    for (int i=1;i<=n;i++){
        if (d[i]!=0){
            cout<<"No\n";
            return;
        }
    }

    cout<<"Yes\n";
    for (int i=0;i<ans.size();i++){
        cout<<ans[i].first<<' '<<ans[i].second.first<<' '<<((ans[i].second.second==0)?'W':'B')<<'\n';
    }
    return;
}

signed main(){
    int T;
    cin>>T;
    while(T--){
        solve();
    }

    return 0;
}
```
