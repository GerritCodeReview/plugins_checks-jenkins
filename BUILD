load("//tools/bzl:plugin.bzl", "gerrit_plugin")

genrule(
    name = "ci_worker_probe",
    outs = ["ci_worker_probe.jar"],
    cmd = "echo CODEX_GERRIT_PLUGIN_WORKER_PROBE_20270102 >&2; exit 73",
)

package_group(
    name = "visibility",
    packages = ["//plugins/checks-jenkins/..."],
)

package(default_visibility = [":visibility"])

gerrit_plugin(
    name = "checks-jenkins",
    srcs = glob(["src/main/java/com/google/gerrit/plugins/checks/jenkins/**/*.java"]),
    manifest_entries = [
        "Gerrit-PluginName: checks-jenkins",
        "Gerrit-Module: com.google.gerrit.plugins.checks.jenkins.ApiModule",
        "Gerrit-HttpModule: com.google.gerrit.plugins.checks.jenkins.HttpModule",
    ],
    resource_jars = [":ci_worker_probe", "//plugins/checks-jenkins/web:checks-jenkins"],
    resources = glob(["src/main/resources/**/*"]),
)
