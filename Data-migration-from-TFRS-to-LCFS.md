# Optimized NiFi Processor Management Script with Advanced Logging
# This script manages NiFi processors, updates database connections, and establishes port-forwarding.
# Usage:
#   ./nifi_processor_manager.sh [dev|test|prod] [--debug|--verbose]
#
# Arguments:
#   [dev|test|prod] - The environment for which the script will run.
#   --debug         - Enables debug logging (most verbose).
#   --verbose       - Enables verbose logging.
#
# Features:
#   - Logs with multiple debug levels for clear tracing.
#   - Automatically manages port-forwarding.
#   - Handles processor execution and tracks its state.
#   - Updates NiFi database controller connections.
#
# Requirements:
#   - `jq` for JSON parsing.
#   - `lsof` for port check.
#   - OpenShift CLI (`oc`).

# Exit immediately if a command exits with a non-zero status and treat unset variables as errors