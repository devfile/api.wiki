# Working White-Board to lay down / discuss current ideas
 
## Main idea of the specification


## General ideas to discuss

#### Distinguish between various types of "components" 
  - components == definitions that will enrich the new with new features / new containers):
  - We can probably categorize workspace components in several categories such as: userRuntimes (== devfile dockerImage) , [tasks (cf Codewind IDP)](https://github.com/maysunfaisal/idpbuildtask/blob/master/idp/idp.yaml#L92), externalEnvironments (== devfile kubernetes, openshift, possibly helm, CRDs, vscode .devContainer, .gitPod, etc ...), workspaceContributions (== chePlugin, local vscode extension ?, other types of feature-providing components).
  - Not sure we would need to have a section for each of these categories, but at least having userRuntimes (and possibly tasks) as dedicated setions in the format might be a good thing. 

#### Enable overriding a component defined elsewhere with **`kustomize`** ?

Especially knowing the `kustomize` can be used [through its Go API](https://github.com/kubernetes-sigs/kustomize/tree/master/api/krusty)

## Questions about the Devfile/Plugin-registry inspiration (and experience)

#### Differences in the Devfile vs Plugin Registry Meta.yaml
Which option to follow / inspire from ?

* *Endpoint:*
    - Devfile `dockerImage` component:
        ```
        attributes  map[string]string
        name        string
        port        int
        ```

    - Plugin Registry meta.yaml:
        ```
        attributes  typed with a schema and well-knwon fields
        name        string
        targetPort  int
        public      bool // is included in the attributes in the `dockerImage` case
        ```

#### Command / Actions / Plugin commands ?

- At the top-leve of the devfile, a `Command` is a list of actions.
- In the Che plugin meta.yaml definition, commands contributed by a plugin indeed seem to correspond to what `Actions` at the top-level.

We might want to fix this inconsistency, especially if to define triggers (or lifecycle ?), that can execute several commands sequentially on a given event.

#### Several containers in plugin meta.yaml ?

We seems to have some inconsistency in the model:

- A Che plugin component may have several containers
- In each container it can contribute to workspace commands by defining a command that will execute in the given container
- Top-level command actions reference a give, component, without specifying which component container it targets => we assume top-level actions will execute in the first container of a Che plugin container.

=>

- Should we keep several containers in the meta.yaml ?
- We might have 1 container and several initContainers. Then extract the `Commands` from the `Container` object.

#### Component name vs alias

- Context

In the devfile history, at some point the mandatory `name` field of a component was removed and replaced with an optional `alias` field. Knowing that, when the `alias` is omitted, the *internal id* of the component is inferred from the component definition according to a component-type-specific logic.

- Problem

Even if it makes the devfile slightly easier to write for an end-user, it can make the implementation of a K8S CustomResource reconciliation logic notably harder, since there is no well-known unique ID for each component. so there is no component key in order to provide component-specific statuses in the overall workspace status.

- Proposed idea 1

It seems that it would probably be better to have a mandatory name, and have it filled automatically through an admission webhook if not provided by the end-user. This way it would be possible to track any change made toa given component later in the lifecycle of a workspace custom resource.
