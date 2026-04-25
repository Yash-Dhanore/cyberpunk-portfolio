;!function(){try { var e="undefined"!=typeof globalThis?globalThis:"undefined"!=typeof global?global:"undefined"!=typeof window?window:"undefined"!=typeof self?self:{},n=(new e.Error).stack;n&&((e._debugIds|| (e._debugIds={}))[n]="50f91e8b-5a4e-bb32-f06e-3a825fff6480")}catch(e){}}();
(globalThis.TURBOPACK||(globalThis.TURBOPACK=[])).push(["object"==typeof document?document.currentScript:void 0,335451,366541,e=>{"use strict";var t=e.i(351623),n=e.i(344480);e.i(975473);let o={},r=t.gql`
    fragment ConnectorContextReplInfo on Repl {
  id
  title
  iconUrl
  url
  timeCreated
  user {
    id
    username
    fullName
    image
  }
}
    `,a=t.gql`
    fragment ConnectorContextConnectionInfo on OintConnection {
  connectionId
  connectorName
  displayName
  iconPath
  status
  type
  environment
  webhookProvider
  repls {
    ...ConnectorContextReplInfo
  }
  predefinedProvider {
    id
    displayName
    description
    baseUrl
    iconPath
  }
}
    ${r}`,s=t.gql`
    fragment ConnectorContext on CurrentUserConnectorContext {
  openIntClientToken
  connectorWhitelist
  connections {
    ...ConnectorContextConnectionInfo
  }
  connectorConfigs {
    id
    type
    connectorName
    displayName
    description
    iconPath
    webhookEvents {
      name
      model
      description
    }
  }
}
    ${a}`,i=t.gql`
    fragment OrgConnectorContext on OrgConnectorContext {
  openIntClientToken
  connectorWhitelist
  connections {
    ...ConnectorContextConnectionInfo
  }
  connectorConfigs {
    id
    type
    connectorName
    displayName
    description
    iconPath
    webhookEvents {
      name
      model
      description
    }
  }
}
    ${a}`,l=t.gql`
    query GetConnectorContext {
  currentUser {
    ... on CurrentUser {
      id
      isSubscribed
      connectorContext {
        ...ConnectorContext
      }
    }
  }
}
    ${s}`,c=t.gql`
    query GetConnectorContextByOrg($orgId: String!) {
  currentUser {
    ... on CurrentUser {
      id
      isSubscribed
      org(orgId: $orgId) {
        __typename
        ... on Org {
          id
          connectorContext {
            ...OrgConnectorContext
          }
        }
        ... on Error {
          __typename
          message
        }
      }
    }
  }
}
    ${i}`;e.s(["ConnectorContextConnectionInfoFragmentDoc",0,a,"ConnectorContextFragmentDoc",0,s,"ConnectorContextReplInfoFragmentDoc",0,r,"GetConnectorContextByOrgDocument",0,c,"GetConnectorContextDocument",0,l,"OrgConnectorContextFragmentDoc",0,i,"useGetConnectorContextByOrgQuery",0,function(e){let t={...o,...e};return n.useQuery(c,t)},"useGetConnectorContextQuery",0,function(e){let t={...o,...e};return n.useQuery(l,t)}],366541);var u=e.i(299020);let d={},p=t.gql`
    query UserConnectorsPage {
  currentUser {
    id
    __typename
    isSubscribed
    connectorContext {
      __typename
      ...ConnectorContext
      ... on Error {
        message
      }
    }
  }
}
    ${s}`,g=t.gql`
    mutation CreateConnection($input: CreateConnectionInput!) {
  createConnection(input: $input) {
    ... on CreateConnection {
      connectionId
    }
    ... on Error {
      message
    }
  }
}
    `,f=t.gql`
    mutation DeleteConnection($input: DeleteConnectionInput!) {
  deleteConnection(input: $input) {
    ... on DeleteConnection {
      success
    }
  }
}
    `,C=t.gql`
    mutation RequestNewConnector($input: RequestNewConnectorInput!) {
  requestNewConnector(input: $input) {
    ... on RequestNewConnectorResult {
      success
    }
  }
}
    `;e.s(["UserConnectorsPageDocument",0,p,"useCreateConnectionMutation",0,function(e){let t={...d,...e};return u.useMutation(g,t)},"useDeleteConnectionMutation",0,function(e){let t={...d,...e};return u.useMutation(f,t)},"useRequestNewConnectorMutation",0,function(e){let t={...d,...e};return u.useMutation(C,t)},"useUserConnectorsPageQuery",0,function(e){let t={...d,...e};return n.useQuery(p,t)}],335451)},829706,e=>{"use strict";var t=e.i(276385),n=e.i(917736),o=e.i(882848),r=e.i(995691),a=e.i(146432),s=e.i(480028);let i=new Set(["FIGMA","CUSTOM_MCP"]),l=new Set(["BITBUCKET_SOURCE_CONTROL","GITHUB_SOURCE_CONTROL","GITLAB_SOURCE_CONTROL"]),c=new Set(["STRIPE"]),u=new Set(["disconnected","error"]),d=new Set(["YOUTUBE"]),p=[{id:"replit-database",name:"Replit Database",type:"PostgreSQL",icon:(0,t.jsx)(n.default,{size:16,color:s.tokens.blueStronger}),link:"https://docs.replit.com/cloud-services/storage-and-databases/sql-database",pane:{type:"neon"}},{id:"replit-app-storage",name:"Replit App Storage",type:"Object Storage",icon:(0,t.jsx)(a.default,{size:16,color:s.tokens.greenStronger}),link:"https://docs.replit.com/cloud-services/storage-and-databases/object-storage",pane:{type:"objectStorage"}},{id:"replit-auth",name:"Replit Auth",type:"Authentication",icon:(0,t.jsx)(r.default,{size:16,color:s.tokens.orangeStronger}),link:"https://docs.replit.com/replit-workspace/replit-auth#replit-auth",pane:{type:"replitAuth"}},{id:"replit-domains",name:"Replit Domains",type:"Domains",icon:(0,t.jsx)(o.default,{size:16,color:s.tokens.tealStronger}),link:"https://docs.replit.com/cloud-services/deployments/domain-purchasing",pane:{type:"deployments"}}];e.s(["APP_SCOPED_CONNECTORS",0,c,"CONNECTOR_DESCRIPTIONS",0,{AGENTMAIL:"Send, receive, and reply to emails using the AgentMail email inbox API.",AMPLITUDE:"Query analytics data, manage event taxonomy, and trigger project runs in Amplitude",ASHBY:"Access job postings, candidates, and applications from your Ashby ATS",ASANA:"Read tasks and project data from Asana workspaces",SPROUTSOCIAL:"Manage social media profiles, posts, messages, and cases from Sprout Social",BITBUCKET:"Access Bitbucket repositories, users, and organizations from Replit",BITBUCKET_SOURCE_CONTROL:"Sync code to Bitbucket repositories from your Replit apps",GITHUB_SOURCE_CONTROL:"Sync code to GitHub repositories from your Replit apps",GITLAB_SOURCE_CONTROL:"Sync code to GitLab projects from your Replit apps",DATABRICKS_M2M:"Execute SQL queries and manage data workflows in Databricks using a service account",BIGQUERY:"Execute SQL queries on Google BigQuery datasets from your Replit apps",BOX:"Access Box files and folders from Replit",CALENDLY:"View Calendly events and event types",CONFLUENCE:"Read users and groups, create and edit content in Confluence spaces",CLICKUP:"Access tasks, projects, and workflows in ClickUp",DATABRICKS:"Execute SQL queries and manage data workflows in Databricks",DISCORD:"Access Discord guild information and user profiles",DROPBOX:"Access Dropbox files, content, and metadata",ELEVENLABS:"AI voice generation and text-to-speech",HEX:"Run data notebooks, manage projects, and trigger Hex project runs via API",OPENAI:"Access your own OpenAI API key instead of default Replit-managed AI integrations",FACEBOOK:"View Facebook profiles, posts, photos, and manage pages",GITHUB:"Access GitHub repositories, users, and organizations from your Replit apps",GOOGLE_CALENDAR:"Read and write Google Calendar events and settings",GOOGLE_DOCS:"Create, read, and edit Google Docs",GOOGLE_DRIVE:"Access and manage Google Drive files and folders",GOOGLE_MAIL:"Send, receive, and manage Gmail messages",GOOGLE_SHEET:"Read and write data in Google Sheets",GOOGLE_SLIDES:"Create, read, and edit Google Slides presentations",HUBSPOT:"Access HubSpot CRM objects, contacts, and deals from Replit",INSTAGRAM:"Manage Instagram business content, messages, and insights",JIRA:"View users and manage Jira work items and issues",LINEAR:"Create and manage Linear issues, comments, and schedules",MONDAY:"Access Monday.com boards and user information",MOBILE_MAPS:"Access mobile maps and locations from Replit",NOTION:"Read and write to Notion workspaces and pages",ONEDRIVE:"Access and manage OneDrive files and folders",OUTLOOK:"Send and receive emails, manage Outlook calendar events",PLAID:"Access Plaid connected bank accounts and transactions",POSTGRES:"Execute read-only SQL queries on PostgreSQL databases",RESEND:"Send transactional emails using the Resend API",REVENUECAT:"Monetize your mobile apps built on Replit",SALESFORCE:"Access Salesforce CRM data and perform operations via REST API",SEGMENT:"Manage Segment sources, destinations, and tracking plans via the Public API",SENDGRID:"Send transactional emails using the SendGrid API",SHAREPOINT:"Read, write, and manage SharePoint sites and documents",SLACK:"Send messages and interact with Slack workspaces",SLACK_AGENT:"Integrate Slack agent capabilities from Replit",SLACK_AGENT_BUILDER:"Build and manage custom Slack agents",STRIPE:"Connect to Stripe to enable seamless and secure payments for your apps",SNOWFLAKE:"Execute SQL queries on Snowflake data warehouses",SPOTIFY:"Access and manage Spotify playlists and libraries",TODOIST:"Read and write to your Todoist tasks and projects",TWILIO:"Send SMS messages and make voice calls using the Twilio API",YOUTUBE:"Upload and manage YouTube videos, channels, and analytics",ZENDESK:"Access Zendesk users and support tickets from Replit",FIGMA:"Allow Replit Agent to view and rapidly build your designs from Figma",CUSTOM_MCP:"Allows Replit Agent to access external MCP servers",ZOOM:"Access Zoom meetings, users, settings, and webinars with admin privileges",WORKATO:"Trigger Workato recipes and call Workato APIs",X:"Access X posts, users, and search using the X API v2 with pay-per-usage pricing",MICROSOFT_FABRIC:"Access Microsoft Fabric workspaces and resources"},"DISCONNECTED_STATUSES",0,u,"MCP_CONNECTORS",0,i,"REPLIT_MANAGED_SERVICES",0,p,"VERSION_CONTROL_CONNECTORS",0,l,"buildConnectionManagementUrl",0,function(e,t,n){let o=`/integrations/${e.toLowerCase()}/apps/${t}`;return n?`/t/${n}${o}`:o},"isAppScopedConnector",0,e=>c.has(e),"isConnectionHealthy",0,e=>!u.has(e??""),"isHiddenUnlessConnected",0,e=>d.has(e),"isMCPConnector",0,e=>i.has(e),"toConnectorName",0,function(e){if(!e)return null;let t=e.toUpperCase();return/^[A-Z][A-Z0-9_]*$/.test(t)?t:null}])},246549,e=>{"use strict";var t=e.i(389959),n=e.i(335451),o=e.i(366541),r=e.i(829706),a=e.i(151027);let s={};e.s(["useConnectors",0,function(e){let i=e?.skip??!1,{orgId:l}=(0,a.useCurrentUserStoredOrgContext)(),c=!!l,{data:u,loading:d,error:p,refetch:g}=(0,o.useGetConnectorContextQuery)({skip:i||c,context:s}),{data:f,loading:C,error:m,refetch:y}=(0,o.useGetConnectorContextByOrgQuery)({variables:{orgId:l??""},skip:i||!c,context:s}),h=u?.currentUser?.__typename==="CurrentUser"?u?.currentUser?.connectorContext:null,O=f?.currentUser?.__typename==="CurrentUser"&&f?.currentUser?.org?.__typename==="Org"?f?.currentUser?.org?.connectorContext:null,x=c?O:h,v=c?m:p,b=c?C:d,S=c?y:g,[E,{loading:I}]=(0,n.useCreateConnectionMutation)(),A=(0,t.useCallback)(async e=>E({...e,refetchQueries:c?[{query:o.GetConnectorContextByOrgDocument,variables:{orgId:l??""}}]:[{query:o.GetConnectorContextDocument}]}),[E,c,l]),R=x&&(c?"OrgConnectorContext"===x.__typename:"CurrentUserConnectorContext"===x.__typename),_=c?f?.currentUser?.__typename==="CurrentUser"&&f.currentUser.isSubscribed:u?.currentUser?.__typename==="CurrentUser"&&u.currentUser.isSubscribed,N=(0,t.useMemo)(()=>{if(!R||"CurrentUserConnectorContext"!==x.__typename&&"OrgConnectorContext"!==x.__typename)return[];let e=[],t=x.connectorWhitelist??[],n=x.connections??[],o=x.connectorConfigs??[],a=n.filter(e=>(t.includes(e.connectorName)||r.MCP_CONNECTORS.has(e.connectorName))&&!r.APP_SCOPED_CONNECTORS.has(e.connectorName)),s=new Set,i=a.filter(e=>r.MCP_CONNECTORS.has(e.connectorName)?(s.add(e.connectorName),!0):!s.has(e.connectorName)&&(s.add(e.connectorName),!0)),l=new Map;o.forEach(e=>{e.connectorName&&e.webhookEvents&&e.webhookEvents.length>0&&l.set(e.connectorName,e.webhookEvents)});let c=o.filter(e=>e.connectorName&&t.includes(e.connectorName)&&!s.has(e.connectorName)&&"CUSTOM_MCP"!==e.connectorName);return i.forEach(t=>{e.push({id:t.connectionId,displayName:t.displayName,iconPath:t.iconPath,connectorName:t.connectorName,connectorType:"connection",type:t.type,webhookEvents:l.get(t.connectorName)})}),c.forEach(t=>{t.connectorName&&e.push({id:t.id,displayName:t.displayName??"Untitled",iconPath:t.iconPath,connectorName:t.connectorName,connectorType:"connectorConfig",type:t.type,webhookEvents:l.get(t.connectorName)})}),e},[R,x]);return v||!R||"CurrentUserConnectorContext"!==x.__typename&&"OrgConnectorContext"!==x.__typename?{token:null,connections:[],connectorConfigs:[],connectorWhitelist:[],slashCommandConnectorItems:[],createConnection:A,loading:b,createConnectionLoading:I,error:v,refetch:S,isSubscribed:_??!1,isOrgContext:c}:{token:x.openIntClientToken,connections:x.connections??[],connectorConfigs:x.connectorConfigs??[],connectorWhitelist:x.connectorWhitelist??[],slashCommandConnectorItems:N,createConnection:A,loading:b,createConnectionLoading:I,error:v,refetch:S,isSubscribed:_??!1,isOrgContext:c}}])},151027,873054,672220,284693,e=>{"use strict";var t=e.i(276385),n=e.i(914981),o=e.i(389959),r=e.i(351623);let a=r.gql`
    fragment OrgFlagsOrg on Org {
  id
  flags {
    id
    type
    value
  }
}
    `;e.s(["OrgFlagsOrgFragmentDoc",0,a],873054);var s=e.i(344480);e.i(975473);var i=e.i(299020);let l={},c=r.gql`
    fragment CurrentUserOrg on Org {
  id
  slug
  currentUserRole
  dealContext {
    dealType
    salesContactEmail
  }
  ...OrgFlagsOrg
}
    ${a}`,u=r.gql`
    query CurrentUserOrgContext {
  getUserOrgContext2 {
    ... on Org {
      ...CurrentUserOrg
    }
  }
}
    ${c}`;function d(e){let t={...l,...e};return s.useQuery(u,t)}let p=r.gql`
    query CurrentUserOrgContextGetOrg($orgSlug: String!) {
  currentUser {
    id
    org(orgSlug: $orgSlug) {
      ... on Org {
        id
        ...CurrentUserOrg
      }
      ... on Error {
        message
      }
    }
  }
}
    ${c}`;function g(e){let t={...l,...e};return s.useQuery(p,t)}let f=r.gql`
    mutation CurrentUserOrgContextUpdateOrgContext($input: UpdateOrgContextInput!) {
  updateOrgContext(input: $input) {
    ... on Org {
      ...CurrentUserOrg
    }
    ... on Error {
      __typename
      message
    }
  }
}
    ${c}`;e.s(["CurrentUserOrgContextDocument",0,u,"CurrentUserOrgContextUpdateOrgContextDocument",0,f,"useCurrentUserOrgContextGetOrgQuery",0,g,"useCurrentUserOrgContextQuery",0,d,"useCurrentUserOrgContextUpdateOrgContextMutation",0,function(e){let t={...l,...e};return i.useMutation(f,t)}],672220),e.i(908796);let C={"flag-sponsorship-bulk-send":"number","flag-org-depl-rules":"boolean","flag-require-git-remote":"boolean","flag-agent-billing-v2-teams":"boolean","flag-org-stack-templates":"boolean","flag-tom-riddle":"boolean","flag-deployments-switch-to-azure":"boolean","flag-experimental-connectors":"string","flag-org-require-security-scan-in-deployment":"boolean","flag-enable-deployment-private-passwords":"boolean","flag-org-custom-mcp-servers":"boolean","flag-org-predefined-mcp-providers":"boolean","flag-org-budgets":"boolean","flag-azure-org-can-use-object-store":"boolean","flag-unified-plans-enterprise":"boolean","flag-self-hosted-git-domains":"boolean","flag-databricks-apps":"boolean","flag-enterprise-deployment-geography-whitelist":"boolean","flag-deployment-geography-selection":"boolean"};function m(e){if(!e||"object"!=typeof e)return!1;let{id:t,type:n,value:o}=e;if(!(t in C))return!1;let r=C[t];return n===r||"number"===r&&"string"===n&&!isNaN(Number(o))}function y(e){return(e.flags||[]).filter(m).reduce((e,{id:t,value:n})=>({...e,[t]:"number"===C[t]?Number(n):n}),{})}e.s(["orgFlags",0,y],284693);var h=e.i(933302);let O=["/evaluations","/import","/integrations","/notifications","/templates","/theme","/@","/~/cli","/grab"],x=(0,o.createContext)(null),v=(0,o.createContext)(null);function b(){let e=(0,o.useContext)(x);if(null===e)throw Error("StoredOrgContextProvider missing!");return e}e.s(["StoredOrgContextProvider",0,function({children:e}){let r=(0,n.useRouter)(),a=r.asPath,s=function(){let e=(0,n.useRouter)().asPath.split("?")[0];if(e.startsWith("/t")){let t=e.split("/");if(t[2])return t[2]}return null}(),i=(0,h.useSyncStatsigOrgContext)(),l=null!=s,c=!l&&O.some(e=>a.startsWith(e)),u=d({skip:"/replEnvironmentDesktop"===r.pathname||"/replEnvironmentMobile"===r.pathname||!c}),p=u.data?.getUserOrgContext2?.__typename==="Org"?u.data.getUserOrgContext2:null,f=g({skip:!l,variables:{orgSlug:s??""}}),C=f.data?.currentUser?.org?.__typename==="Org"?f.data.currentUser.org:null,m=c?u.loading:f.loading,b=l?C:c?p:null;i(b?.id,b?.dealContext?.dealType);let[S,E]=(0,o.useState)({orgId:b?.id,orgSlug:b?.slug,orgRole:b?.currentUserRole??void 0,orgDealContext:b?.dealContext??void 0});(0,o.useEffect)(()=>{m||E({orgId:b?.id,orgSlug:b?.slug,orgRole:b?.currentUserRole??void 0,orgDealContext:b?.dealContext??void 0})},[b,m]);let I=(0,o.useCallback)(e=>E(e),[]),A=(0,o.useMemo)(()=>b?y(b):{},[b]);return(0,t.jsx)(v.Provider,{value:I,children:(0,t.jsx)(x.Provider,{value:{flags:A,orgId:S.orgId,orgSlug:S.orgSlug,orgRole:S.orgRole,orgDealContext:S.orgDealContext,loading:m},children:e})})},"getOrgTrackingContext",0,e=>e?`Org:${e.id}`:"Personal","useCurrentUserStoredOrgContext",0,b,"useIsCurrentOrgEnterprise",0,function(){let e=b();return e.orgDealContext?.dealType==="enterprise"||e.orgDealContext?.dealType==="enterprise_trial"},"useSetOptimisticOrg",0,function(){let e=(0,o.useContext)(v);if(null===e)throw Error("StoredOrgContextProvider missing!");return e}],151027)},60337,e=>{e.v({decoratedInputInput:"Input-module__7pJrIG__decoratedInputInput",decoratedInputRoot:"Input-module__7pJrIG__decoratedInputRoot",input:"Input-module__7pJrIG__input",inputAutosize:"Input-module__7pJrIG__inputAutosize"})},528710,711486,e=>{"use strict";var t=e.i(276385),n=e.i(389959),o=e.i(964304),r=e.i(10425),a=e.i(983420),s=new Map;function i(e){var t=s.get(e);t&&t.destroy()}function l(e){var t=s.get(e);t&&t.update()}var c=null;"u"<typeof window?((c=function(e){return e}).destroy=function(e){return e},c.update=function(e){return e}):((c=function(e,t){return e&&Array.prototype.forEach.call(e.length?e:[e],function(e){return function(e){if(e&&e.nodeName&&"TEXTAREA"===e.nodeName&&!s.has(e)){var t,n=null,o=window.getComputedStyle(e),r=(t=e.value,function(){i({testForHeightReduction:""===t||!e.value.startsWith(t),restoreTextAlign:null}),t=e.value}),a=(function(t){e.removeEventListener("autosize:destroy",a),e.removeEventListener("autosize:update",l),e.removeEventListener("input",r),window.removeEventListener("resize",l),Object.keys(t).forEach(function(n){return e.style[n]=t[n]}),s.delete(e)}).bind(e,{height:e.style.height,resize:e.style.resize,textAlign:e.style.textAlign,overflowY:e.style.overflowY,overflowX:e.style.overflowX,wordWrap:e.style.wordWrap});e.addEventListener("autosize:destroy",a),e.addEventListener("autosize:update",l),e.addEventListener("input",r),window.addEventListener("resize",l),e.style.overflowX="hidden",e.style.wordWrap="break-word",s.set(e,{destroy:a,update:l}),l()}function i(t){var r,a,s=t.restoreTextAlign,l=void 0===s?null:s,c=t.testForHeightReduction,u=o.overflowY;if(0!==e.scrollHeight&&("vertical"===o.resize?e.style.resize="none":"both"===o.resize&&(e.style.resize="horizontal"),(void 0===c||c)&&(r=function(e){for(var t=[];e&&e.parentNode&&e.parentNode instanceof Element;)e.parentNode.scrollTop&&t.push([e.parentNode,e.parentNode.scrollTop]),e=e.parentNode;return function(){return t.forEach(function(e){var t=e[0],n=e[1];t.style.scrollBehavior="auto",t.scrollTop=n,t.style.scrollBehavior=null})}}(e),e.style.height=""),a="content-box"===o.boxSizing?e.scrollHeight-(parseFloat(o.paddingTop)+parseFloat(o.paddingBottom)):e.scrollHeight+parseFloat(o.borderTopWidth)+parseFloat(o.borderBottomWidth),"none"!==o.maxHeight&&a>parseFloat(o.maxHeight)?("hidden"===o.overflowY&&(e.style.overflow="scroll"),a=parseFloat(o.maxHeight)):"hidden"!==o.overflowY&&(e.style.overflow="hidden"),e.style.height=a+"px",l&&(e.style.textAlign=l),r&&r(),n!==a&&(e.dispatchEvent(new Event("autosize:resized",{bubbles:!0})),n=a),u!==o.overflow&&!l)){var d=o.textAlign;"hidden"===o.overflow&&(e.style.textAlign="start"===d?"end":"start"),i({restoreTextAlign:d,testForHeightReduction:!0})}}function l(){i({testForHeightReduction:!0,restoreTextAlign:null})}}(e)}),e}).destroy=function(e){return e&&Array.prototype.forEach.call(e.length?e:[e],i),e},c.update=function(e){return e&&Array.prototype.forEach.call(e.length?e:[e],l),e});var u=c;e.s(["default",0,u],711486);var d=e.i(208018),p=e.i(2664),g=e.i(406664),f=e.i(919073),C=e.i(60337);let m=(0,n.forwardRef)(({dataCy:e,style:n,...r},a)=>{let s=(0,g.useCreateInteractiveInput)();return(0,t.jsx)(o.Input,{...r,"data-cy":e,ref:a,clsx:[C.default.input,s.clsx],style:n?{...s.style,...n}:s.style})});m.displayName="Input";let y=(0,n.forwardRef)(({autoSize:e,dataCy:n,style:o,...a},s)=>{let i=(0,g.useCreateInteractiveInput)();return e?(0,t.jsx)(h,{...a,dataCy:n,style:o,ref:s}):(0,t.jsx)(r.TextArea,{...a,"data-cy":n,ref:s,clsx:[C.default.input,i.clsx],style:o?{...i.style,...o}:i.style})});y.displayName="MultiLineInput";let h=(0,n.forwardRef)(({dataCy:e,style:o,...a},s)=>{let{ref:i}=function(){let[e,t]=(0,n.useState)(null);return(0,d.default)(()=>{if(e&&e){let t=new MutationObserver(()=>{u.update(e)});return t.observe(e,{subtree:!0,childList:!0,characterData:!0}),u(e),requestAnimationFrame(()=>{u.update(e)}),()=>{u.destroy(e),t.disconnect()}}},[e]),{ref:t}}(),l=(0,g.useCreateInteractiveInput)(),c=(0,p.useMergeRefs)([s,i],{breadcrumb:"client/rui/Input.tsx"});return(0,t.jsx)(r.TextArea,{...a,ref:c,"data-cy":e,clsx:[C.default.input,C.default.inputAutosize,l.clsx],style:o?{...l.style,...o}:l.style})});h.displayName="MultiLineInputAutosize";let O=(0,n.forwardRef)(({iconLeft:e,iconRight:n,className:r,inputClassName:s,dataCy:i,...l},c)=>{let u=(0,g.useCreateInteractiveInput)();return(0,t.jsxs)(f.ShadesSurface,{clsx:[C.default.decoratedInputRoot,u.clsx,r],style:u.style,elevate:!1,children:[(0,t.jsx)(a.IconProvider,{size:16,children:e}),(0,t.jsx)(o.Input,{...l,"data-cy":i,ref:c,clsx:[C.default.input,C.default.decoratedInputInput,s]}),(0,t.jsx)(a.IconProvider,{size:16,children:n})]})});O.displayName="DecoratedInput";let x=(0,n.forwardRef)(({left:e,right:n,className:r,inputClassName:a,dataCy:s,...i},l)=>{let c=(0,g.useCreateInteractiveInput)();return(0,t.jsxs)(f.ShadesSurface,{clsx:[C.default.decoratedInputRoot,c.clsx,r],style:c.style,elevate:!1,children:[e,(0,t.jsx)(o.Input,{...i,"data-cy":s,ref:l,clsx:[C.default.input,C.default.decoratedInputInput,a]}),n]})});x.displayName="CustomDecoratedInput",e.s(["CustomDecoratedInput",0,x,"DecoratedInput",0,O,"Input",0,m,"MultiLineInput",0,y],528710)},419635,e=>{"use strict";var t=e.i(276385),n=e.i(421376),o=e.i(389959),r=e.i(624071),a=e.i(661594),s=e.i(406664),i=e.i(643484),l=e.i(61732),c=e.i(792789);let u=l.SpecializedView.a,d=(0,o.forwardRef)(function({colorway:e,disabled:o,iconLeft:l,iconRight:d,variant:p="default",size:g="default",stretch:f,text:C,secondaryText:m,href:y,as:h,prefetch:O,replace:x,scroll:v,shallow:b,alignment:S,noNextLink:E,loading:I,dataCy:A,style:R,shrink:_,translate:N,...w},T){let U=(0,i.getTextVariant)(g),P=(0,i.getIconSize)(g),k=(0,s.useCreateInteractive)({variant:"default"===p?void 0:p,colorway:e,loading:I}),L=(0,a.usePressedProps)(),M=(0,t.jsx)(i.ButtonContent,{text:C,secondaryText:m,iconLeft:l,iconRight:d,size:g,iconSize:P,textVariant:U,alignment:S}),D={display:"flex",...k.style,...(0,i.getButtonCssVars)({variant:p,size:g,shrink:_,stretch:f,alignment:S}),...R};if(!o){let e={ref:T,clsx:[c.default.button,k.clsx],style:D,role:"link",translate:N,...(0,r.mergeProps)(L,w)};if(E){if("string"!=typeof y)throw Error("Expected href to be a string");return(0,t.jsx)(u,{dataCy:A,href:y,...e,children:M})}return(0,t.jsx)(n.default,{"data-cy":A,as:h,href:y,prefetch:O,replace:x,scroll:v,shallow:b,...e,children:M})}return(0,t.jsx)(u,{dataCy:A,ref:T,"aria-disabled":o,clsx:[c.default.button,k.clsx],role:"link",style:D,translate:N,...w,children:M})});e.s(["ButtonLink",0,d])},437572,(e,t,n)=>{"use strict";function o(e,t,n,o){return!1}Object.defineProperty(n,"__esModule",{value:!0}),Object.defineProperty(n,"getDomainLocale",{enumerable:!0,get:function(){return o}}),e.r(566077),("function"==typeof n.default||"object"==typeof n.default&&null!==n.default)&&void 0===n.default.__esModule&&(Object.defineProperty(n.default,"__esModule",{value:!0}),Object.assign(n.default,n),t.exports=n.default)},79781,(e,t,n)=>{"use strict";Object.defineProperty(n,"__esModule",{value:!0}),Object.defineProperty(n,"errorOnce",{enumerable:!0,get:function(){return o}});let o=e=>{}},466950,(e,t,n)=>{"use strict";Object.defineProperty(n,"__esModule",{value:!0});var o={default:function(){return E},useLinkStatus:function(){return S}};for(var r in o)Object.defineProperty(n,r,{enumerable:!0,get:o[r]});let a=e.r(887602),s=e.r(478902),i=a._(e.r(389959)),l=e.r(303949),c=e.r(176682),u=e.r(831826),d=e.r(26015),p=e.r(81072),g=e.r(208816),f=e.r(659902),C=e.r(437572),m=e.r(484509),y=e.r(697739);e.r(79781);let h=new Set;function O(e,t,n,o){if(!("u"<typeof window)&&(0,c.isLocalURL)(t)){if(!o.bypassPrefetchedCheck){let r=t+"%"+n+"%"+(void 0!==o.locale?o.locale:"locale"in e?e.locale:void 0);if(h.has(r))return;h.add(r)}e.prefetch(t,n,o).catch(e=>{})}}function x(e){return"string"==typeof e?e:(0,u.formatUrl)(e)}let v=i.default.forwardRef(function(e,t){let n,o,{href:r,as:a,children:u,prefetch:h=null,passHref:v,replace:b,shallow:S,scroll:E,locale:I,onClick:A,onNavigate:R,onMouseEnter:_,onTouchStart:N,legacyBehavior:w=!1,transitionTypes:T,...U}=e;n=u,w&&("string"==typeof n||"number"==typeof n)&&(n=(0,s.jsx)("a",{children:n}));let P=i.default.useContext(g.RouterContext),k=!1!==h,{href:L,as:M}=i.default.useMemo(()=>{if(!P){let e=x(r);return{href:e,as:a?x(a):e}}let[e,t]=(0,l.resolveHref)(P,r,!0);return{href:e,as:a?(0,l.resolveHref)(P,a):t||e}},[P,r,a]),D=i.default.useRef(L),j=i.default.useRef(M);w&&(o=i.default.Children.only(n));let G=w?o&&"object"==typeof o&&o.ref:t,[B,q,z]=(0,f.useIntersection)({rootMargin:"200px"}),F=i.default.useCallback(e=>{(j.current!==M||D.current!==L)&&(z(),j.current=M,D.current=L),B(e)},[M,L,z,B]),$=(0,y.useMergedRef)(F,G);i.default.useEffect(()=>{!P||q&&k&&O(P,L,M,{locale:I})},[M,L,q,I,k,P?.locale,P]);let H={ref:$,onClick(e){w||"function"!=typeof A||A(e),w&&o.props&&"function"==typeof o.props.onClick&&o.props.onClick(e),!P||e.defaultPrevented||function(e,t,n,o,r,a,s,i,l){let u,{nodeName:d}=e.currentTarget;if(!("A"===d.toUpperCase()&&((u=e.currentTarget.getAttribute("target"))&&"_self"!==u||e.metaKey||e.ctrlKey||e.shiftKey||e.altKey||e.nativeEvent&&2===e.nativeEvent.which)||e.currentTarget.hasAttribute("download"))){if(!(0,c.isLocalURL)(n)){r&&(e.preventDefault(),location.replace(n));return}e.preventDefault(),(()=>{if(l){let e=!1;if(l({preventDefault:()=>{e=!0}}),e)return}let e=s??!0;"beforePopState"in t?t[r?"replace":"push"](n,o,{shallow:a,locale:i,scroll:e}):t[r?"replace":"push"](o||n,{scroll:e})})()}}(e,P,L,M,b,S,E,I,R)},onMouseEnter(e){w||"function"!=typeof _||_(e),w&&o.props&&"function"==typeof o.props.onMouseEnter&&o.props.onMouseEnter(e),P&&O(P,L,M,{locale:I,priority:!0,bypassPrefetchedCheck:!0})},onTouchStart:function(e){w||"function"!=typeof N||N(e),w&&o.props&&"function"==typeof o.props.onTouchStart&&o.props.onTouchStart(e),P&&O(P,L,M,{locale:I,priority:!0,bypassPrefetchedCheck:!0})}};if((0,d.isAbsoluteUrl)(M))H.href=M;else if(!w||v||"a"===o.type&&!("href"in o.props)){let e=void 0!==I?I:P?.locale;H.href=P?.isLocaleDomain&&(0,C.getDomainLocale)(M,e,P?.locales,P?.domainLocales)||(0,m.addBasePath)((0,p.addLocale)(M,e,P?.defaultLocale))}return w?i.default.cloneElement(o,H):(0,s.jsx)("a",{...U,...H,children:n})}),b=(0,i.createContext)({pending:!1}),S=()=>(0,i.useContext)(b),E=v;("function"==typeof n.default||"object"==typeof n.default&&null!==n.default)&&void 0===n.default.__esModule&&(Object.defineProperty(n.default,"__esModule",{value:!0}),Object.assign(n.default,n),t.exports=n.default)},421376,(e,t,n)=>{t.exports=e.r(466950)},661594,e=>{"use strict";var t=e.i(729967);e.s(["usePressedProps",0,function(e){let{pressProps:n,isPressed:o}=(0,t.usePress)(e??{});return{...n,"data-pressed":!!o||void 0,"data-rac":""}}])},843400,e=>{e.v({modalContent:"EmbedModal-module__oAShma__modalContent",overlay:"EmbedModal-module__oAShma__overlay",overlayTopAligned:"EmbedModal-module__oAShma__overlayTopAligned"})},554370,e=>{"use strict";var t=e.i(276385),n=e.i(389959),o=e.i(486597),r=e.i(624071),a=e.i(342942),s=e.i(739261),i=e.i(969407),l=e.i(918542),c=e.i(691636),u=e.i(61732),d=e.i(843400);e.s(["EmbedModal",0,function({isOpen:e,onRequestClose:p,children:g,maxWidth:f=800,maxHeight:C,centered:m=!0,zIndex:y,className:h,portalContainer:O}){let x=(0,i.useIsSSR)(),v=(0,n.useRef)(null),b=(0,o.useOverlayTriggerState)({isOpen:e,onOpenChange:e=>{e||p()}}),{modalProps:S,underlayProps:E}=(0,l.useModalOverlay)({isDismissable:!0,isKeyboardDismissDisabled:!1,shouldCloseOnInteractOutside:e=>!(e.tagName.toLowerCase().includes("1password")||e.tagName.toLowerCase().includes("com-1password")||e.hasAttribute("data-op-target")||e.hasAttribute("data-op-id")||Array.from(e.attributes).some(e=>e.name.startsWith("data-1p-"))||e.className?.toString().includes("op-")||null!==e.closest('[class*="1password"]')||null!==e.closest('[class*="op-"]')||null!==e.closest("[data-op-target]"))},b,v),{dialogProps:I}=(0,s.useDialog)({"aria-label":"Embed content"},v);return((0,n.useEffect)(()=>{let t=t=>{"Escape"===t.key&&e&&p()};return document.addEventListener("keydown",t),()=>document.removeEventListener("keydown",t)},[e,p]),x||!e)?null:(0,t.jsx)(a.Overlay,{portalContainer:O??document.body,children:(0,t.jsx)("div",{...E,className:m?d.default.overlay:`${d.default.overlay} ${d.default.overlayTopAligned}`,style:{zIndex:y??c.DefaultModalZIndex},children:(0,t.jsx)("div",{...(0,r.mergeProps)(S,I),ref:v,className:`${d.default.modalContent} ${h||""}`,style:{maxWidth:f,maxHeight:C??"calc(100vh - 64px)"},children:(0,t.jsx)(u.View,{children:g})})})})}])}]);

//# debugId=50f91e8b-5a4e-bb32-f06e-3a825fff6480
//# sourceMappingURL=11lwjo11.722p.js.map