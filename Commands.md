## Command line interface
<table>
                    <tr>
                        <td><code>/help</code></td>
                        <td>Show this screen.</td>
 <td>Example</td>
                    </tr>
                    <tr>
                        <td><code>/new</code></td>
                        <td>Create a new chat.</td>
<td>[user@>>>>]: /new</td>
                    </tr>
                    <tr>
                        <td><code>/list</code></td>
                        <td>List all chats.</td>
<td>[user@>>>>]: /list</td>
                    </tr>
                    <tr>
                        <td><code>/open [NUMBER]</code></td>
                        <td>Open chat. Run /list to view the [NUMBER]</td>
 <td>[user@>>>>]: /open 2</td>
                    </tr>
                    <tr>
                        <td><code>/load [PATH]/[FILE].zip</code></td>
                        <td>Load ZIP backup.</td>
 <td>[user@>>>>]: /load /home/backup.zip</td>
                    </tr>
                    <tr>
                        <td><code>/rename [NUMBER] [NEW_NAME]</code></td>
                        <td>Rename chat by ID. Run /list to view the [NUMBER].</td>
 <td>[user@>>>>]: /rename 2 hello</td>
                    </tr>
                    <tr>
                        <td><code>/delete [NUMBER]</code></td>
                        <td>Delete selected chat.</td>
 <td>[user@>>>>]: /delete 3</td>
                    </tr>
                    <tr>
                        <td><code>/zip</code></td>
                        <td>Backup contents to a zip file. Located at `data/backup/`</td>
<td>[user@>>>>]: zip</td>
                    </tr>
                    <tr>
                        <td><code>/ingest [PATH] or [.json,txt,md]</code></td>
                        <td>Add documents to RAG.</td>
 <td>[user@>>>>]: /ingest /home/file.txt</td>
                    </tr>
                    <tr>
                        <td><code>/search [TERM]</code></td>
                        <td>Make web search with DuckDuckGo.</td>
 <td>[user@>>>>]: /search The is the price of Bitcoin today?</td>
                    </tr>
                    <tr>
                        <td><code>/restart</code></td>
                        <td>Reload all plugins, chats, LLMs.</td>
<td>[user@>>>>]: /restart</td>
                    </tr>
                    <tr>
                        <td><code>/quit, /exit, /bye</code></td>
                        <td>Exit.</td>
<td>[user@>>>>]: /quit</td>
                    </tr>
                </table>

---

## WebGPT